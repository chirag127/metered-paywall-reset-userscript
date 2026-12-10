# metered-paywall-reset

Single-file userscript. `metered-paywall-reset.user.js` at repo root IS the
product. No build, no deps, `@grant none`.

## Method (best method - do not revert to overlay-clicking)

| Step | Source |
|------|--------|
| Read | `script[type="application/ld+json"]` → first `Article`/`NewsArticle`/`BlogPosting` node with `articleBody` > 200 chars |
| AMP | same-origin `fetch()` of `?amp`, `/amp`, `?outputType=amp`, `<path>.amp`; extract JSON-LD or common article selectors |
| Archive | open `https://archive.ph/newest/<url>` and `https://web.archive.org/web/2026/<url>` |
| Reset | delete paywall-named cookies (JS-visible only) + matching localStorage/sessionStorage keys, then reload |

The reader is a **local overlay**: the original page is left untouched. Never rewrite
`document.body` — publishers' scripts break and the user loses the original.

## Rules

- One file, zero deps, `@grant none`. Bump `@version`; keep `@updateURL`/`@downloadURL` on raw `main`.
- Broad `@match *://*/*` is intentional (this is a general news tool). Gate the UI behind an
  article check + the `Alt+P` hotkey; do not show a panel on every page.
- HttpOnly cookies cannot be read or deleted from JS — say so in the README instead of pretending the reset is total.
- Guard every global hotkey with `isTyping()`.
- Do not add a server, a proxy, or a publisher API call. The whole point is that the page already has the text.

## Install docs

Shared guide: https://github.com/chirag127/userscript-install-guide — link it, never duplicate install steps.

## Test

Install the reviewed artifact through the normal approval flow, open a news article, press
`Alt+P`, click **1 · Read articleBody** and confirm the reader shows the text. Then try
**2 · AMP** and **3 · Archive fallback**. Check `sctl debug console --level error` for
errors.

## Why this file remains

These rules preserve this script's platform-specific behavior and compatibility boundaries; the collection guide does not define them.

## Local syntax check

Run `node --check metered-paywall-reset.user.js` from this repository. This checks syntax, not installed or live-site behavior.
