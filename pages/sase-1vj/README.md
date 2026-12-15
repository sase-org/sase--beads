# Bead: sase-1vj — test\_typed\_clan\_kill\_after\_pause\_stays\_cancelled fails with ChopBatchError: launch request is missing

[Bead Pages](../README.md) / sase-1vj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1gt.w0--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1gt.w0.md) · **Size:** large
**Created:** 2026-11-26 16:39:54 EST

## Description

Shard 5 of Master Gate run 45870206302 failed tests/axe/test_axe_chop_batch_process_recovery.py::test_typed_clan_kill_after_pause_stays_cancelled with ChopBatchError: launch request is missing. The next Master Gate's shard 5 passed. This plan does not fix it.

---

\## Flake report

- **Test:** `tests/axe/test_axe_chop_batch_process_recovery.py::test_typed_clan_kill_after_pause_stays_cancelled`
- **Repro:** ``

Master Gate run 45870206302 shard 5 failed with ChopBatchError: launch request is missing; the next Master Gate shard 5 passed on the same tree.

## Lineage

```mermaid
flowchart TD
    n0["sase-1vj: test_typed_clan_kill_after_pause_stays_cancelled fails with ChopBatchError: launch request is missing [ready]"]
```
