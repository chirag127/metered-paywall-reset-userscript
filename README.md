> Maintained in [chirag127/metered-paywall-reset-userscript](https://github.com/chirag127/metered-paywall-reset-userscript). [Install](https://raw.githubusercontent.com/chirag127/metered-paywall-reset-userscript/main/metered-paywall-reset.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# 🔓 Metered Paywall Reset

Read the full text behind a **metered paywall** without an account: pull the
`articleBody` the publisher already ships in JSON-LD, fall back to the public **AMP**
copy, or hand off to a **public archive** — and reset the local meter cookie so the
counter starts over. No login, no server, no build.

> Metered paywalls count how many articles you read in a cookie / localStorage. The
> article is usually still in the HTML for search engines. This script reads that copy
> locally and shows it in a clean reader. It does not call a publisher API and does not
> send the page anywhere.

## Install

First read the shared **[userscript install guide](https://github.com/chirag127/userscript-install-guide)**
(how to set up ScriptCat / Tampermonkey). Then click:

**[Install metered-paywall-reset.user.js](https://raw.githubusercontent.com/chirag127/metered-paywall-reset-userscript/main/metered-paywall-reset.user.js)**

## Use

A 🔓 chip appears bottom-right on every page (or press **Alt+P**). Open a news article to use it.

| Button | What it does |
|--------|--------------|
| **1 · Read articleBody** | Parses the page's `application/ld+json` and opens a clean reader with the full `articleBody` text. |
| **2 · AMP** | Tries the same-origin AMP copies (`?amp=1` or `&amp=1`, `/amp`, `?outputType=amp`, `<path>.amp`) and reads their body; falls back to opening the `amp.` host. |
| **3 · Archive fallback** | Opens three tabs: `archive.ph/newest/…`, the Wayback Machine, and the archive.ph search URL `https://archive.ph/https://<host><path>`. |
| **Reset meter** | Deletes paywall/meter cookies and storage keys for this site, then reloads. |
| **Clear all site data** | Aggressive reset: every cookie and storage key for this origin. Use only if the targeted reset missed. |

The reader lets you **Copy**, **Download .txt**, or jump back to the **Original**.

## Method

| Source | How it is read |
|--------|----------------|
| JSON-LD | `script[type="application/ld+json"]` → any `Article` / `NewsArticle` / `BlogPosting` node with an `articleBody` > 200 chars |
| AMP | `fetch()` of same-origin `?amp=1` (or `&amp=1`), `/amp`, `?outputType=amp`, `<path>.amp`; body extracted from JSON-LD or common article selectors |
| Archive | Opens `archive.ph/newest`, `web.archive.org` and `archive.ph/https://<host><path>` (public snapshots) in three new tabs |
| Meter reset | Deletes cookies whose name matches `paywall|meter|regwall|piano|tinypass|poool|subscri|article.?count|article.?view|views?|visited|premium|gate|p13n|wall` (case-insensitive), plus matching `localStorage` / `sessionStorage` keys |

`@grant none` — everything runs with the page's own origin.

## Limitations

- **HttpOnly cookies** are invisible to JavaScript, so a few publishers' counters cannot be cleared from the page. Use the site's own "clear cookies" or the aggressive reset.
- Many publishers removed `articleBody` from JSON-LD (it was an SEO convenience). Those pages fall back to AMP or an archive.
- AMP pages may be partial or truncated; the reader shows exactly what the copy contains.
- Archive snapshots can be stale or missing for brand-new articles.
- This is a reader convenience, not a licence to redistribute. Respect each publisher's terms.

## Test

There is no test suite. Run a syntax check:

```sh
node --check metered-paywall-reset.user.js
```

Healthy output is empty with exit code 0. Then install the script, open a news article, press Alt+P and try each button.

## Configuration

There are no settings. Behavior is fixed by constants at the top of the script: `ARTICLE_TYPES`, `PAYWALL_RE` and `BODY_SELECTORS`. Edit them and bump `@version` to change matching.

## Project layout

| Path | Purpose |
|------|---------|
| `metered-paywall-reset.user.js` | The userscript. Install and update URLs point here. |
| `metered-paywall-reset-userscript.user.js` | Byte-identical legacy copy. v1.0.0 installs still update from this path; it goes away after the next version bump moves them. |
| `AGENTS.md` | Agent rules for this repo. |
| `okf/` | Knowledge bundle. |
| `LICENSE` | MIT license. |

## Merged: Paywall Bypass

The former `chirag127/paywall-bypass-userscript` (Paywall Bypass v1.0.0) used the
same JSON-LD, AMP and archive method. It is merged into this script and its
repository is deleted. Its one extra AMP form (`<path>.amp`) is now tried here
too. If you had Paywall Bypass installed, it no longer gets updates: remove it
and install this script instead.

## License

[MIT](LICENSE) © 2026 chirag127
