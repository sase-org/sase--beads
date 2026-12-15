# Bead: sase-1qf — test\_guard\_p95\_latency exceeds its 1.0s p95 bound under a loaded full suite

[Bead Pages](../README.md) / sase-1qf

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1q4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q4.land.md) · **Size:** large
**Created:** 2026-10-31 07:31:43 EDT

## Description

\## Flake report

- **Test:** `tests/llm_provider/test_claude_helper_guard.py::test_guard_p95_latency`
- **Repro:** `sase tool run check (ToolRun 36a999e251b12a4bd9998cd06b24f614)`

Reported by sase-1q4.2 note #2 (epic sase-1q4, vocab phase, 2026-10-30): under the loaded full-suite lane of sase tool run check 36a999e251b12a4bd9998cd06b24f614 the test measured p95 1.11s against its <1.0s bound; rerun in isolation on the unchanged tree it passed at 0.57s. 1 failure observed, parallel-only; serial isolation passes. The vocab phase did not touch llm_provider code.

## Lineage

```mermaid
flowchart TD
    n0["sase-1qf: test_guard_p95_latency exceeds its 1.0s p95 bound under a loaded full suite [ready]"]
```
