---
type: Policy
description: Design decisions for the Metered Paywall Reset userscript.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Read text the page already ships (JSON-LD, AMP). Do not click overlays. Source: AGENTS.md.
- Show text in a local overlay. Never rewrite `document.body`; publisher scripts break.
- No server, proxy or publisher API. Single file, zero deps, `@grant none`.
- Broad `@match` is intentional. UI is a small chip plus Alt+P, not an open panel.
- HttpOnly cookies cannot be cleared from JS. The README says so.
- AMP fetches use `credentials: "omit"` and only same-origin URLs.
- Two identical `.user.js` files exist on purpose. Release v1.0.0 (commit 7301044) set
  `@updateURL` and `@downloadURL` to `metered-paywall-reset-userscript.user.js`. Commit eb9b33d
  moved them to `metered-paywall-reset.user.js` without a version bump, so installs made before
  eb9b33d still poll the old file. Keep the old file until those installs have moved:
  1. The next release bumps `@version` in both files (both already carry the new URLs).
  2. Installed copies then update from the old file and pick up the new `@updateURL`.
  3. Delete `metered-paywall-reset-userscript.user.js` in a later release.
  Verified from Git history 2026-12-10.
- This repo is the merge target for `paywall-bypass-userscript` (round 13 decision, 2026-12-10).
