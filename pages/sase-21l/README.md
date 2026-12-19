# Bead: sase-21l — test\_bump\_microbench\_uses\_thread\_cpu\_time\_under\_a\_busy\_sibling flakes under loaded check

[Bead Pages](../README.md) / sase-21l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-20d.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.land/README.md) · **Size:** large
**Created:** 2026-12-19 14:34:54 EST

## Description

Proposed by sase-20d.1 (note #1) and sase-20d.6 (note #2). Failed under loaded scoped-check full-lane run 7c4e48a4ec9228427f3407c4a5041623 on clean master (58138de7af), then passed immediately in isolated pytest (0.13s call duration) on the exact same tree. Distinct pytest node from closed sase-1q0 (test_bump_microbench_stays_within_two_microseconds).

---

\## Flake report

- **Test:** `tests/footprint/test_tui.py::test_bump_microbench_uses_thread_cpu_time_under_a_busy_sibling`
- **Repro:** `.venv/bin/pytest tests/footprint/test_tui.py::test_bump_microbench_uses_thread_cpu_time_under_a_busy_sibling`

Failed in sase-20d.1 full check and sase-20d.6 ToolRun 7c4e48a4ec9228427f3407c4a5041623 under parallel host load; passed 1/1 in 0.13s in isolated serial pytest on unchanged HEAD 58138de7af.

## Lineage

```mermaid
flowchart TD
    n0["sase-21l: test_bump_microbench_uses_thread_cpu_time_under_a_busy_sibling flakes under loaded check [open]"]
```
