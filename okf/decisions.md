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
- Why two identical `.user.js` files exist is not documented. [GUESS] The second name matches the repo name for catalog use.
