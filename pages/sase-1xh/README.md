# Bead: sase-1xh — test\_admitted\_run\_executes\_its\_child\_once fails when a loaded host runs the child slower than the 0.3s slot wait

[Bead Pages](../README.md) / sase-1xh

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-b9.test\_axe\_chop\_escalation.0--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.toobig-b9.test_axe_chop_escalation.0.md) · **Size:** small
**Created:** 2026-12-12 13:37:01 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ve][1] | Adjacent tool-admission flake, closed; different node and cause, but the same loaded-host trigger |
| related | [bead:sase-1vw][2] | Adjacent tool-admission flake, closed; different node, the same loaded-host trigger |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ve/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vw/README.md

<!-- sase:links:end -->

## Description

`test_admitted_run_executes_its_child_once` compares two unrelated wall-clock intervals.
The queue wait is fixed at roughly 0.3 s by `threading.Timer(0.3, settle_run, ...)`, and
the test asserts that the child's own `duration_ms` is smaller than it. That is meant to
prove `duration_ms` is measured from the spawn and excludes the wait, but a loaded host
can take longer than 0.3 s to spawn and settle a trivial `echo`, and then the assertion
fails although the product behaved correctly.

Root cause is the test, not admission. Prove the same claim without racing the host: for
example, compare the recorded spawn/start stamp with the slot-grant stamp, or drive the
clock, instead of requiring the child to finish faster than the wait.

---

\## Flake report

- **Test:** `tests/tool/test_admission.py::test_admitted_run_executes_its_child_once`
- **Repro:** `sase tool run check (loaded full lane); serial: .venv/bin/python -m pytest tests/tool/test_admission.py::test_admitted_run_executes_its_child_once`

Failed once in ToolRun ef9dccc1241892b9f298bd2d51daf7c2 (`sase tool run check`, full test
lane, one worker, 64770 passed, host load average about 35-39 when the run started) on a
tree based on 7ea3c61c27. The only local changes were a split of
`tests/test_axe_chop_escalation.py`, which does not touch tool admission.

On the same unchanged tree the node then passed 16 of 16 isolated serial reruns (load
average about 6-14). Observed fail rate: 1 of 17, only in the loaded full lane.

Failing assertion (`tests/tool/_admission_settlement.py:105`):
`assert run["duration_ms"] < record_for_run(run_id)["wait_ms"]`. The captured stderr shows
`check slot granted after 262ms` and `succeeded exit=0 duration=282ms`, so 282 < 262 is
false.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xh: test_admitted_run_executes_its_child_once fails when a loaded host runs the child slower than the 0.3s slot wait [ready]"]
```
