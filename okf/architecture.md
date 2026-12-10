---
type: Architecture
description: Structure of the single-file Metered Paywall Reset userscript.
tags: [userscript, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `metered-paywall-reset.user.js`. `@grant none`, `@noframes`, `@run-at document-idle`, `@match *://*/*`.

## Parts

- Constants: `ARTICLE_TYPES`, `PAYWALL_RE`, `BODY_SELECTORS`, and a `state` object (`route`, `busy`, `article`).
- JSON-LD: `ldNodes`, `flatten`, `findArticleLD` find an article node with `articleBody`.
- Text fallback: `textFromDoc` uses JSON-LD or `BODY_SELECTORS`.
- Reader: `openReader`, `closeReader`, `copyText`, `downloadText`. A local overlay; the page is not rewritten.
- AMP: `ampCandidates` builds `?amp=1`, `/amp`, `?outputType=amp`, `<path>.amp` (from the merged paywall-bypass script) and an `amp.` host URL. `readAmp` fetches only same-origin ones with `credentials: "omit"`, else opens the `amp.` host in a new tab.
- Archive: `archiveLinks` and `openArchives` open three tabs: archive.ph/newest, web.archive.org, and the archive.ph search URL `https://archive.ph/https://<host><path>`.
- Reset: `cookieNames`, `delCookie` (tries several paths and domains), `clearStorage`, `resetMeter(all)`. Reloads after 700 ms.
- Panel: `build`, `log`, `collapse`, `refreshStatus`, `drag`, `togglePanel`, `styleSheet`.
- Boot: `boot` sets `data-mpr-booted`, adds styles, builds the panel, re-attaches it via `MutationObserver`, polls `routeTick` every second for SPA navigation, and binds Alt+P guarded by `isTyping()`.
