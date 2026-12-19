# Bead: sase-214 — bob-plugins: route remaining cross-repo fixture tests through scripts/bob-cli-checkout.cjs

[Bead Pages](../README.md) / sase-214

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** small
**Created:** 2026-12-19 09:05:06 EST

## Description

Proposed by phase sase-1yx.4.1.6 (forwarded on sase-1yx.4 note #17) after introducing `scripts/bob-cli-checkout.cjs` for `dev-d`.

---

\## Feature proposal

Update the eight remaining cross-repo fixture test scripts in `gh:bobs-org/bob-plugins` (`req-close-vectors.cjs`, `task-reqs-vectors.cjs`, `test-dependent-moves-vectors.cjs`, `test-ledger-tools-task-instants.cjs`, `test-ledger-tools-relation-mentions.cjs`, `test-navigation-mail-close-vectors.cjs`, `test-task-drawers-twin-copies.cjs`, and `test-navigation-hotkeys-task-move-plan.cjs`) to resolve bob-cli through `scripts/bob-cli-checkout.cjs` so they honor `BOB_CLI_DIR` from external checkouts.

Those eight scripts already skipped cleanly outside a bob-cli layout and did not fail `npm test` in `sase-1yx.4.1.6` (`dev-d`).

## Lineage

```mermaid
flowchart TD
    n0["sase-214: bob-plugins: route remaining cross-repo fixture tests through scripts/bob-cli-checkout.cjs [open]"]
```
