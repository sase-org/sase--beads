# Bead: sase-25n — staged\_handoff\_reconcile takes about a week to reach a fresh stranded handoff on apollo

[Bead Pages](../README.md) / sase-25n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-25m](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25m/README.md) · **Size:** medium
**Created:** 2026-12-27 07:35:41 EST

## Description

Found while diagnosing sase-25m (two apollo agents stuck on a held monitor handoff).

`staged_handoff_reconcile` is the job that recovers a finalized handoff after its runner dies. On a
machine with a long history it takes days to reach a fresh one, because almost all of its budget goes
to handoffs that were adopted long ago.

Measured on apollo, 2026-12-27:

- 1,567 runs have a `.sase_handoff_staged.json`. 1,560 of them have an `adopted` receipt; 7 do not.
- Every pass that ran reported only `already_adopted`: `inspected=32 already_adopted=32 deferred=4..24
  reason=budget_exhausted`, or the leftover `inspected=4..12`.
- Passes run about 65 minutes apart, and a page of 128 index rows usually needs two passes. With
  12,124 run directories, one full cycle takes roughly a week.
- At 12:09 UTC on 2026-12-27 the cursor was still at runs from 2026-11-17 and 2026-11-18.

`select_candidate` picks a run because the staged file exists. It never checks the receipt, so an
adopted handoff costs the same as a stranded one. Both cursors also walk oldest first.

This did not cause the sase-25m stall: those two handoffs had a `handoff_not_adopted` receipt, which
the policy does not retry automatically. It does delay every handoff whose runner died before it
wrote a receipt.

Suggested direction: skip runs whose receipt is `adopted` and whose successor needs no delivery, and
look at recent runs first. Keep adopted runs with a pending delivery as candidates.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/staged_handoff/reconcile.rs (select_candidate, staged_reconcile_page); src/sase/axe/staged_handoff_reconcile.py`

On apollo, read ~/.sase/axe/staged_handoff_reconcile.json and the latest logs in ~/.sase/axe/lumberjacks/housekeeping/chops/staged_handoff_reconcile/runs/. The cursor lags weeks behind and every pass reports only already_adopted.

A handoff whose runner died before it wrote a receipt stays stranded for days, and its agent looks like it is still running.

## Lineage

```mermaid
flowchart TD
    n0["sase-25n: staged_handoff_reconcile takes about a week to reach a fresh stranded handoff on apollo [open]"]
```
