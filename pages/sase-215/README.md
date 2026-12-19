# Bead: sase-215 — bob-plugins: fix forced-colors override specificity on review\_thin and neutral agent chips

[Bead Pages](../README.md) / sase-215

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** small
**Created:** 2026-12-19 09:07:57 EST

## Description

Proposed by phase sase-1yx.4.1.6 (forwarded on sase-1yx.4 note #18). Verified in `bob-plugins/plugins/bob-ledger-tools/styles.css:10434-10488`: `thin` and `neutral` lack explicit `@media (forced-colors: active)` overrides whereas `pending`/`asks`/`checking` have them.

---

\## Bug

- **Location:** `gh:bobs-org/bob-plugins plugins/bob-ledger-tools/styles.css:10434-10488`

Inspect `.bob-agent-chip[data-bob-agent-tone="thin"]` and `neutral` under `@media (forced-colors: active)`: the attribute-selector tone rule has higher specificity than `body.bob-agent-chips .bob-agent-chip` while `forced-color-adjust: none` is set, so `--text-warning` amber leaks instead of system forced colors.

Breaks high-contrast / forced-colors accessibility compliance for `review_thin` and `unknown` (neutral) agent chips.

## Lineage

```mermaid
flowchart TD
    n0["sase-215: bob-plugins: fix forced-colors override specificity on review_thin and neutral agent chips [open]"]
```
