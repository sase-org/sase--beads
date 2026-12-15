# Bead: sase-1qa — bench\_tui\_jk Archive warm-open-to-first-rows exceeds its budget on athena with no owning bead

[Bead Pages](../README.md) / sase-1qa

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1q5.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q5.land.md) · **Size:** large
**Created:** 2026-10-31 00:32:34 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ge][1] | Sibling bench_tui_jk failures from the same sase-1q5.5 runs |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ge/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/ace/tui/bench_tui_jk_archive.py::test_bench_archive_warm_open_to_first_rows`

Not intermittent on athena: phase sase-1q5.5 (epic sase-1q5) ran `pytest -s -m slow tests/ace/tui/bench_tui_jk.py` on 2026-10-30, once on the clean-tree baseline (8 failed, 11 passed, 592.78 s) and once after its change (8 failed, 11 passed, 614.51 s). The archive warm-open budget node failed both times. The phase's change (Agents capacity/title patches and runtime aggregation) does not touch the Archive view. The other seven failing nodes already have owners (sase-1ge, sase-1gf, sase-lx, sase-199), each corroborated with the same evidence on 2026-10-31. This node had none. Next step: rerun on a quiet host to separate a host-load budget miss from a real Archive warm-open regression. Then either fix the warm-open path or recalibrate the budget with evidence. Reported in sase-1q5.5 note #1.

## Lineage

```mermaid
flowchart TD
    n0["sase-1qa: bench_tui_jk Archive warm-open-to-first-rows exceeds its budget on athena with no owning bead [ready]"]
```
