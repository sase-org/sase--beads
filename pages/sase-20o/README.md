# Bead: sase-20o — Admission waiter can miss the waiting header when its holder timer fires before the first poll

[Bead Pages](../README.md) / sase-20o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zz.6.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.6.land/README.md) · **Size:** small
**Created:** 2026-12-19 00:16:24 EST

## Description

tests/tool/_admission_wait.py starts a 0.4 s Timer before admit_before_spawn enters its polling loop. On a slow runner the holder can settle before _report_waiting calls show_header. The waited flag proves a record exists even for immediate admission. Synchronize settlement on the actual waiting observation with bounded cleanup. Keep the counts, ordering, wait_ms and grant checks. This is separate from the duration_ms comparison in sase-1xh.

---

\## Flake report

- **Test:** `tests/tool/test_admission.py::test_waiter_prints_counts_then_the_grant_and_records_the_wait`
- **Repro:** `.venv/bin/python -m pytest -q tests/tool/test_admission.py::test_waiter_prints_counts_then_the_grant_and_records_the_wait`

cf62396637, https://github.com/sase-org/sase/actions/runs/50441916346/job/155640143860. One loaded CI failure at _admission_wait.py:50 (headers empty). The phase passed solo in 0.54 s and lander passed serially in 0.73 s, 0/2 serial failures.

## References

- file:explicit:73cf1614a5fa1760f3e1fc5f

## Lineage

```mermaid
flowchart TD
    n0["sase-20o: Admission waiter can miss the waiting header when its holder timer fires before the first poll [open]"]
```
