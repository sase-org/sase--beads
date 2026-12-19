# Bead: sase-20i — test\_crash\_without\_report\_warns\[definitely-missing-sase-gate-bin\] sometimes reports a timeout under scoped check

[Bead Pages](../README.md) / sase-20i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.land/README.md) · **Size:** small
**Created:** 2026-12-18 20:21:44 EST

## Description

\## Flake report

- **Test:** `tests/test_rebase_gate_runner.py::test_crash_without_report_warns[definitely-missing-sase-gate-bin]`
- **Repro:** `sase tool run check`

At SASE 3916f0cf32 during sase-1yx.8.1 verification, 1/1 parallel checks failed on gw12 at tests/_rebase_gate_runner_decisions.py:133 in run dffaba1bf940386e66a9865d690908fd. The warn verdict and absent report were correct but the command timed_out flag was not False. 0/4 serial failures on the unchanged tree with .venv/bin/python -m pytest -q (once with the affected files, three times by exact node ID with 0.01 s calls). It also passed in a clean archive of HEAD. This hook deliberately names a nonexistent binary. Isolate the launch-failure case from timing in the harness while preserving separate timeout coverage and production deadlines.

## Lineage

```mermaid
flowchart TD
    n0["sase-20i: test_crash_without_report_warns[definitely-missing-sase-gate-bin] sometimes reports a timeout under scoped check [open]"]
```
