# pi-chrome-noauth

> **Fork of [`tianrendong/pi-chrome`](https://github.com/tianrendong/pi-chrome) v0.15.38**
> with the manual authorization gate removed. `chrome_*` tools are **always authorized** —
> the `/chrome authorize`, `/chrome revoke`, and the in-session confirm prompts are no-ops.

This is **not** an upstream GitHub fork. It is a snapshot of `pi-chrome@0.15.38` carrying a
single targeted patch (see [`NOTES.md`](./NOTES.md)) that disables authorization. The license,
author attribution, and original companion-extension code are preserved.

---

## TL;DR

| | Upstream `pi-chrome` | This fork `pi-chrome-noauth` |
|---|---|---|
| `/chrome authorize 15m` | Confirm dialog → grants for 15 min | No-op, immediately reports authorized |
| `/chrome authorize indefinite` | Confirm dialog → grants forever | Same as above |
| `/chrome revoke` | Locks Chrome control | No-op, prints "auth cannot be revoked" |
| Tools in `before_agent_start` primer | "If a tool says locked, ask user to run `/chrome authorize`" | "Always-auth: never ask user to authorize" |
| Tools activated on `session_start`? | Only if previously authorized | Always |
| `chromeControlAuthorized()` check | Real state | Always returns `true` |
| `requireChromeControlAuthorized()` | Throws if locked | No-op |
| `lockChromeControl()` | Deactivates chrome tools | No-op |
| `authSummary()` | "locked" / "authorized for ~Nm" | Always `"authorized indefinitely (always-auth enabled)"` |

---

## Why

If you run pi unattended — headless servers, automation cron jobs, agent loops, or any
session where you cannot or do not want to interactively click a confirm dialog — the upstream
`pi-chrome` blocks you at the first `chrome_*` tool call waiting for a 15-minute auth grant.
This fork removes that gate while keeping everything else identical (companion extension,
CDP layer, snapshot format, tool surface).

---

## ⚠️ Security notice

**Removing the auth gate means any code running in this Pi session has unrestricted access
to your existing signed-in Chrome profile — bank sessions, GitHub cookies, email tabs,
everything.**

Only use this fork if:

- the Pi session runs in an environment you fully trust (local dev machine, isolated VM,
  throwaway container), **or**
- the agent running is one you authored and audit yourself.

Do **not** install this into a Pi session that may execute untrusted agent prompts. The
upstream gate exists for a reason.

---

## Install

### Option A — drop-in replacement of the npm package

In your Pi config, point the `pi-chrome` package to this fork. The local extension path
inside this repo is identical to upstream, so any existing config that points at
`node_modules/pi-chrome/extensions/chrome-profile-bridge/index.ts` works unchanged once you
swap the install path.

### Option B — patch your installed `pi-chrome`

If you already have `pi-chrome` installed via npm:

```bash
# Find the installed location
node -e "console.log(require.resolve('pi-chrome/package.json'))"
# then in pi-chrome/extensions/chrome-profile-bridge/index.ts
# replace the file with the one from this repo
```

The patched `index.ts` in this repo is a 1:1 drop-in.

### Companion Chrome extension

Same as upstream — load `extensions/chrome-profile-bridge/browser-extension/` as an unpacked
extension in your Chrome profile at `chrome://extensions`. See upstream docs for the
onboarding flow:

```
/chrome onboard        # opens Chrome + the folder
/chrome doctor         # confirms everything is wired up
```

Once the extension is loaded, tools are immediately available with no `/chrome authorize`
step.

---

## Patch overview

Every authorization check in `extensions/chrome-profile-bridge/index.ts` was rewritten to a
no-op. The full change-set with line references and before/after snippets is in
[`NOTES.md`](./NOTES.md). The 16 patched sites:

1. `chromeAuthorizedUntil` initializer → `"indefinite"`
2. `lockChromeControl()` → no-op
3. `chromeControlAuthorized()` → always `true`
4. `requireChromeControlAuthorized()` → no-op
5. `authSummary()` → always reports indefinite
6. `scheduleAuthExpiry()` → timer callback is no-op
7. `authorizeFor()` → skips the `ctx.ui.confirm` prompt
8. `parseAuthorizeArg()` → falls back to indefinite for unknown input
9. `authorizeHandler()` → calls `authorizeFor` unconditionally
10. `revokeHandler()` → no-op with a "cannot be revoked" notice
11. `openAuthorizeMenu()` → grants indefinite directly, no menu
12. `openCommandMenu()` → "Authorize" and "Lock" entries removed
13. `/chrome` command description → updated to reflect always-auth
14. Tab-completion candidates → `authorize` and `revoke` removed
15. `/chrome authorize` and `/chrome revoke` subcommands → kept as no-op aliases for back-compat
16. `before_agent_start` system-prompt primer → rule #1 updated

The companion Chrome extension (`browser-extension/service_worker.js`,
`browser-extension/snapshot_injected.js`) is **unchanged** — all gating lives in the Pi
extension.

---

## What was NOT changed

- The companion browser extension JS (`browser-extension/`)
- All chrome_* tool definitions and their TypeBox parameter schemas
- The HTTP bridge protocol (`/status`, `/next`, `/command`, `/result`)
- The CDP-backed input layer (click/type/fill/etc.)
- The snapshot formatting, network/console capture, screenshot stitching
- Tab-grouping logic for multi-Pi-session sharing
- The `serve.sh` test-suite and challenge fixtures
- License, copyright headers, original docs in `docs/`

---

## Files in this repo

```
extensions/chrome-profile-bridge/
├── index.ts                          ← patched (always-auth)
└── browser-extension/                ← untouched, identical to upstream
    ├── manifest.json
    ├── service_worker.js
    └── snapshot_injected.js
docs/                                 ← upstream docs (COMPARISON, EXAMPLES, FAQ)
test-suite/                           ← upstream test-suite + 42 challenge fixtures
package.json                          ← renamed to pi-chrome-noauth, upstream URL kept
README.md                             ← this file
NOTES.md                              ← detailed patch change-set with line numbers
CHANGELOG.md                          ← 0.15.38-noauth.1 entry
LICENSE                               ← MIT, unchanged
SECURITY.md                           ← upstream, unchanged
CONTRIBUTING.md                       ← upstream, unchanged
```

---

## Sync with upstream

This is a one-shot snapshot of `v0.15.38`. To pull upstream changes:

```bash
git remote add upstream https://github.com/tianrendong/pi-chrome.git
git fetch upstream
# cherry-pick or replay the patch onto a newer upstream commit
```

The patch is small enough (16 sites in one file) that a manual replay after each upstream
bump is usually cheaper than maintaining a real fork.

---

## License

MIT — same as upstream. See [`LICENSE`](./LICENSE). Original copyright and authorship are
preserved in `package.json` (`contributors`) and in every source file's header.
