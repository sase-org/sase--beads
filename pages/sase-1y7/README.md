# Bead: sase-1y7 — The = and == model menus rebuild the model catalog on the UI thread for every keystroke (~22 ms)

[Bead Pages](../README.md) / sase-1y7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** medium
**Created:** 2026-12-14 09:56:58 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1u6][1] | Also moves TUI work off the UI thread; does not list this path |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1u6/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1xx.8 note #2 (epic sase-1xx), which measured it. `peek_cached_model_completion_catalog` has a warm static catalog but reapplies live overlays on every call, which rebuilds the alias views; that reaches `load_merged_config`, which resolves the project layout about 30 times. It runs once per keystroke and twice per accept. The epic's new key hints reuse the menu's rows, so they add no reads.

Cache the overlaid result by config token plus override and disable state, or take it from a snapshot built off the UI thread.

---

\## Bug

- **Location:** `src/sase/macro/model_completion.py peek_cached_model_completion_catalog`

Open the `=` menu in the composer and time `peek_cached_model_completion_catalog()` per key: about 22 ms per call on athena.

Typing lag in the composer while a model menu is open.

## Lineage

```mermaid
flowchart TD
    n0["sase-1y7: The = and == model menus rebuild the model catalog on the UI thread for every keystroke (~22 ms) [ready]"]
```
