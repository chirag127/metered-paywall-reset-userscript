---
type: Reference
description: Local commands for checking the userscript.
tags: [commands, checks]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

No package.json, build or test suite.

## Syntax check

```sh
node --check metered-paywall-reset.user.js
```

Healthy output: nothing, exit code 0. Verified 2026-12-07.

## Copy check

```sh
cmp metered-paywall-reset.user.js metered-paywall-reset-userscript.user.js && echo SAME
```

Healthy output: `SAME`. Verified 2026-12-07.

## Manual test

Install the script, open a news article, press Alt+P, click "1 · Read articleBody", then try AMP and Archive.
