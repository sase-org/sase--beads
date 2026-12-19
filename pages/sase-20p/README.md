# Bead: sase-20p — Warmup GC proof intermittently retains one Macro and five InputArg objects in Master Gate

[Bead Pages](../README.md) / sase-20p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zz.6.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.6.land/README.md) · **Size:** large
**Created:** 2026-12-19 00:16:34 EST

## Description

Investigate the ownership chain that puts sase.macro.models.Macro and InputArg in the SAVEALL measurement at tests/ace/tui/test_refresh_warmup_gc.py:511. Check loaded shard ordering and background work. Keep the zero-garbage and live hint/warmup assertions. The old sase-1v2 failure retained FinalizerInventoryWorkerResult and sase-1zq found a pending fleet-refresh task. Neither was reported here. The fleet and preview stubs in d611a69e16 are present.

---

\## Flake report

- **Test:** `tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`
- **Repro:** `.venv/bin/python -m pytest -q tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`

cf62396637, https://github.com/sase-org/sase/actions/runs/50441916346/job/155640143859. One loaded CI failure with _sase_garbage(report) returning one Macro and five InputArg. The unchanged node passed serially in 13.46 s (0/1 serial failures).

## References

- file:explicit:73cf1614a5fa1760f3e1fc5f

## Lineage

```mermaid
flowchart TD
    n0["sase-20p: Warmup GC proof intermittently retains one Macro and five InputArg objects in Master Gate [open]"]
```
