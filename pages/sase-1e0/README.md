# Bead: sase-1e0 — axe\_descriptions PNG tests use hard-coded indexes rebaselined with wrong rows after routine sort

[Bead Pages](../README.md) / sase-1e0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0uw](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0uw.md) · **Size:** small
**Created:** 2026-10-01 13:30:32 EDT

## Description

\## Bug

- **Location:** `tests/ace/tui/visual/test_ace_png_snapshots_axe_descriptions.py`

Run the axe_descriptions snapshot tests at master: hard-coded row indexes select different routines than before 880f1f863e, and the stored goldens show the wrong selected rows.

Goldens lock in wrong-row selections, hiding future regressions in the descriptions panel.

## Lineage

```mermaid
flowchart TD
    n0["sase-1e0: axe_descriptions PNG tests use hard-coded indexes rebaselined with wrong rows after routine sort [ready]"]
```
