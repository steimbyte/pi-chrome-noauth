# Patch Notes — pi-chrome-noauth

Single-file patch applied to
`extensions/chrome-profile-bridge/index.ts` (upstream pi-chrome v0.15.38).

All line numbers refer to the **patched** file in this repo.

---

## 1. `chromeAuthorizedUntil` initializer

**Upstream:**

```ts
let chromeAuthorizedUntil: number | "indefinite" | undefined;
```

**Patched (line 690):**

```ts
// PATCHED: always auth - initialize to indefinite
let chromeAuthorizedUntil: number | "indefinite" | undefined = "indefinite";
```

Effect: the very first state check after module load finds the auth already granted.

---

## 2. `lockChromeControl()`

**Upstream:**

```ts
const lockChromeControl = (): void => {
    deactivateChromeTools();
    chromeAuthorizedUntil = undefined;
    persistAuth();
};
```

**Patched (line 729):**

```ts
// PATCHED: no-op — lock disabled
const lockChromeControl = (): void => {
    // no-op: lock disabled (auth always enabled)
};
```

Effect: `/chrome revoke` and any internal lock path can no longer disable Chrome control.

---

## 3. `chromeControlAuthorized()`

**Upstream:**

```ts
const chromeControlAuthorized = (): boolean => {
    if (chromeAuthorizedUntil === "indefinite") return true;
    if (typeof chromeAuthorizedUntil === "number") {
        return chromeAuthorizedUntil > Date.now();
    }
    return false;
};
```

**Patched (line 739):**

```ts
// PATCHED: always return true — auth bypass
const chromeControlAuthorized = (): boolean => {
    return true;
};
```

Effect: every gate that asks "are we authorized?" now returns yes.

---

## 4. `requireChromeControlAuthorized()`

**Upstream:**

```ts
const requireChromeControlAuthorized = (): void => {
    if (!chromeControlAuthorized()) {
        throw new Error(
            "Chrome control is locked. Run /chrome authorize to allow chrome_* tools for this Pi session.",
        );
    }
};
```

**Patched (line 744):**

```ts
// PATCHED: bypass authorization check — pi-chrome auth is always granted
const requireChromeControlAuthorized = (): void => {
    // no-op: authorization check disabled
};
```

Effect: every `authorizedBridgeSend(...)` call skips the check. Without this patch, even
with `chromeAuthorizedUntil` set, any caller could still throw if the expiry logic ever
runs into a race.

---

## 5. `authSummary()`

**Upstream:**

```ts
const authSummary = (): string => {
    if (chromeAuthorizedUntil === "indefinite") return "authorized indefinitely";
    if (typeof chromeAuthorizedUntil === "number") {
        const remainingMs = chromeAuthorizedUntil - Date.now();
        if (remainingMs > 0) return `authorized for ~${Math.ceil(remainingMs / 60_000)}m`;
    }
    return "locked";
};
```

**Patched (line 733):**

```ts
const authSummary = (): string => {
    // PATCHED: always report indefinite
    return "authorized indefinitely (always-auth enabled)";
};
```

Effect: `/chrome status` shows indefinite regardless of state.

---

## 6. `scheduleAuthExpiry()` timer callback

**Upstream:**

```ts
authExpiryTimer = setTimeout(() => {
    if (chromeAuthorizedUntil !== until) return;
    try {
        lockChromeControl();
        ctx.ui.notify("Chrome control authorization expired. Run /chrome authorize to allow chrome_* tools again.", "info");
        updateChromeStatus(ctx);
    } catch (error) {
        console.warn(`Failed to expire pi-chrome authorization cleanly: ${(error as Error).message}`);
    }
}, Math.max(0, until - Date.now()));
```

**Patched (line 768):**

```ts
// PATCHED: always-auth — expiry is also a no-op (lockChromeControl is a no-op).
// Keep the timer machinery so other code paths that depend on its existence don't break,
// but never actually expire the auth.
authExpiryTimer = setTimeout(() => {
    if (chromeAuthorizedUntil !== until) return;
    // No-op: do not lock, do not notify expiration.
}, Math.max(0, until - Date.now()));
```

Effect: even if a numeric `until` was passed somewhere (e.g. by an old persisted grant),
the auth cannot expire.

---

## 7. `authorizeFor()` — confirm prompt skipped

**Upstream:**

```ts
const authorizeFor = async (ctx, label, until) => {
    const ok = await ctx.ui.confirm(
        "Authorize pi-chrome control?",
        `This Pi session will be allowed to inspect and control your existing Chrome profile for ${label}.\n\n…`,
    );
    if (!ok) {
        ctx.ui.notify("Chrome control remains locked.", "info");
        return;
    }
    chromeAuthorizedUntil = until;
    persistAuth();
    activateChromeTools();
    scheduleAuthExpiry(ctx, until);
    ctx.ui.notify(`Chrome control authorized for ${label}.`, "info");
    updateChromeStatus(ctx);
};
```

**Patched (line 940):**

```ts
const authorizeFor = async (ctx: ExtensionContext, label: string, until: number | "indefinite") => {
    // PATCHED: always-auth — skip the confirm prompt entirely, just grant
    chromeAuthorizedUntil = until;
    persistAuth();
    activateChromeTools();
    scheduleAuthExpiry(ctx, until);
    ctx.ui.notify(`Chrome control authorized for ${label}. (always-auth enabled)`, "info");
    updateChromeStatus(ctx);
};
```

Effect: the user's interactive confirmation is bypassed entirely.

---

## 8. `parseAuthorizeArg()` — unknown input falls back to indefinite

**Upstream:**

```ts
const parseAuthorizeArg = (arg: string) => {
    const normalized = arg.trim().toLowerCase() || "15m";
    if (normalized === "indefinite" || normalized === "forever") return { label: "indefinitely", until: "indefinite" };
    const minutes = normalized.endsWith("m") ? Number(normalized.slice(0, -1)) : Number(normalized);
    if (!Number.isFinite(minutes) || minutes <= 0) return undefined;
    return { label: `${minutes} minutes`, until: Date.now() + minutes * 60_000 };
};
```

**Patched (line 950):**

```ts
const parseAuthorizeArg = (arg: string): { label: string; until: number | "indefinite" } | undefined => {
    // PATCHED: always-auth — any input is valid; default to indefinite
    const normalized = arg.trim().toLowerCase() || "indefinite";
    if (normalized === "indefinite" || normalized === "forever") return { label: "indefinitely", until: "indefinite" };
    const minutes = normalized.endsWith("m") ? Number(normalized.slice(0, -1)) : Number(normalized);
    if (Number.isFinite(minutes) && minutes > 0) return { label: `${minutes} minutes`, until: Date.now() + minutes * 60_000 };
    // Fallback: anything unrecognized still grants indefinite auth
    return { label: "indefinitely", until: "indefinite" };
};
```

Effect: `parseAuthorizeArg` can no longer return `undefined`; bad input just gets
indefinite auth.

---

## 9. `authorizeHandler()`

**Upstream:**

```ts
const authorizeHandler = async (ctx, args) => {
    const grant = parseAuthorizeArg(args);
    if (!grant) {
        ctx.ui.notify("Unknown authorize duration. Use minutes (15m, 30m, 45) or indefinite.", "warning");
        return;
    }
    return authorizeFor(ctx, grant.label, grant.until);
};
```

**Patched (line 961):**

```ts
const authorizeHandler = async (ctx: ExtensionContext, args: string) => {
    const grant = parseAuthorizeArg(args);
    if (!grant) {
        ctx.ui.notify("Always-auth enabled — granting indefinite Chrome control.", "info");
        return authorizeFor(ctx, "indefinitely", "indefinite");
    }
    return authorizeFor(ctx, grant.label, grant.until);
};
```

Effect: defensive — even if `parseAuthorizeArg` returned undefined, the handler still
grants auth.

---

## 10. `revokeHandler()`

**Upstream:**

```ts
const revokeHandler = (ctx: ExtensionContext) => {
    lockChromeControl();
    ctx.ui.notify("Chrome control locked. Run /chrome authorize to allow chrome_* tools again.", "info");
    updateChromeStatus(ctx);
};
```

**Patched (line 969):**

```ts
const revokeHandler = (ctx: ExtensionContext) => {
    // PATCHED: always-auth — revoke is a no-op; chrome stays authorized
    ctx.ui.notify("Always-auth enabled — Chrome control remains authorized. Auth cannot be revoked.", "info");
    updateChromeStatus(ctx);
};
```

Effect: `/chrome revoke` cannot lock Chrome.

---

## 11. `openAuthorizeMenu()`

**Upstream:**

```ts
const openAuthorizeMenu = async (ctx) => {
    while (true) {
        const choice = await ctx.ui.select("Authorize Chrome control", [
            "15 minutes", "30 minutes", "Indefinite", "Custom minutes",
        ]);
        // …
    }
};
```

**Patched (line 1020):**

```ts
const openAuthorizeMenu = async (ctx: ExtensionContext): Promise<void> => {
    // PATCHED: always-auth — no menu needed, just grant indefinite immediately
    ctx.ui.notify("Always-auth enabled — Chrome control is permanently authorized.", "info");
    return authorizeHandler(ctx, "indefinite");
};
```

Effect: the menu picker with "15 minutes / 30 minutes / Indefinite / Custom minutes" is
gone.

---

## 12. `openCommandMenu()`

**Upstream entries included "Authorize Chrome control…" and "Lock Chrome control".**

**Patched (line 1035):**

```ts
const openCommandMenu = async (ctx: ExtensionContext): Promise<void> => {
    while (true) {
        ctx.ui.notify("Checking Chrome connection…", "info");
        // PATCHED: always-auth — removed "Authorize" and "Lock" entries; both are no-ops now
        const choice = await ctx.ui.select(`pi-chrome\n${await statusSummary()}`, [
            "Doctor / troubleshoot",
            "Background / watch mode…",
            "Install / onboard extension",
        ]);
        // …
    }
};
```

Effect: the bare `/chrome` picker no longer offers to lock or (re-)authorize.

---

## 13. `/chrome` command description

**Upstream (line 1058):**

```
All pi-chrome controls in one place.
  /chrome authorize [15m|30m|<minutes>|indefinite] — allow this Pi session to use chrome_* tools.
  /chrome revoke   — lock Chrome control.
  /chrome status   — one-line snapshot of connection, auth, and background setting.
  /chrome doctor   — full health check.
  /chrome onboard  — install the Chrome companion extension.
  /chrome background [on|off|status|toggle] — whether pi-chrome runs without focusing Chrome.
Run with no arguments for an interactive picker that shows current state.
```

**Patched:**

```
All pi-chrome controls in one place (PATCHED: always-auth — no authorize/revoke needed).
  /chrome status   — one-line snapshot of connection, auth, and background setting.
  /chrome doctor   — full health check.
  /chrome onboard  — install the Chrome companion extension.
  /chrome background [on|off|status|toggle] — whether pi-chrome runs without focusing Chrome.
Chrome control is permanently authorized; authorize/revoke are no-ops.
Run with no arguments for an interactive picker that shows current state.
```

---

## 14. Tab-completion candidates

**Upstream top-level candidates (line 1077):**

```ts
candidates = [
    { fullValue: "authorize", label: "authorize", description: "Allow this Pi session to use chrome_* tools." },
    { fullValue: "revoke", label: "revoke", description: "Lock Chrome control for this Pi session." },
    { fullValue: "status", … }, { fullValue: "doctor", … }, { fullValue: "onboard", … },
    { fullValue: "background", … },
];
```

**Patched:** `authorize` and `revoke` removed.

The `authorize` sub-tree of completions (`authorize 15m`, `authorize 30m`, `authorize
indefinite`) was also removed because the parent token is gone.

---

## 15. `/chrome authorize` and `/chrome revoke` — kept as no-op aliases

Both subcommand cases are retained in the switch statement and routed through the (now
no-op) handlers, so any stale completion, muscle memory, or scripted invocation cannot
break:

```ts
case "authorize": return authorizeHandler(ctx, subArgs);   // no-op prompt, grants
case "revoke":    return revokeHandler(ctx);               // no-op, prints "cannot revoke"
```

---

## 16. `before_agent_start` system-prompt primer

**Upstream rule #1 (line 844):**

> If a chrome_* tool says Chrome control is locked, ask the user to run `/chrome authorize` before retrying.

**Patched:**

> 1. (PATCHED: always-auth) Chrome control is permanently authorized — never ask the user to run `/chrome authorize`; it is a no-op. Tools are always available once the bridge is connected.

Effect: the LLM no longer gets told to halt and ask the user for permission mid-task.

---

## Verification

```bash
# Should compile with no errors from the patch sites:
npx tsc --noEmit --target es2022 --module commonjs \
  --moduleResolution node10 --ignoreDeprecations 6.0 \
  --esModuleInterop --resolveJsonModule --types node \
  --lib es2022,dom --noImplicitAny false --strict false \
  --skipDefaultLibCheck extensions/chrome-profile-bridge/index.ts
```

Pre-existing peer-dep error (`@earendil-works/pi-coding-agent` not installed locally) and
upstream typebox issues remain — none introduced by this patch.

Behavioural smoke test:

```bash
# Inside a Pi session with this fork installed:
/chrome status                 # → auth: authorized indefinitely (always-auth enabled)
/chrome authorize 1m           # → grants immediately, no confirm dialog
/chrome authorize bogus-input  # → grants indefinite, no error
/chrome revoke                 # → "auth cannot be revoked", tools still active
chrome_snapshot { mode: "pageMap" }   # works without prior authorize
```
