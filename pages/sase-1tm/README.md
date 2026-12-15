# Bead: sase-1tm — Chop batch cancellation leaves dispatching members live after generation cancellation

[Bead Pages](../README.md) / sase-1tm

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1e0--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1e0.md) · **Size:** large
**Created:** 2026-11-18 12:24:14 EST · **Closed:** 2026-11-19 06:31:05 EST

## Description

\## CI failure

- **Node:** `tests/axe/test_axe_chop_batch_replay.py::test_clan_cancellation_during_launch_settles_current_and_stops_next`

The companion `tests/axe/test_axe_chop_batch_store.py::test_cancellation_priority_and_reconcile_selection` also fails on serial rerun. The cancellation event leaves a member in `dispatching`, and replay does not raise after the generation is canceled. Observed at HEAD `fc0abbd54c286f1dcf285bf1f717418ce9e3257b`; both failed in the broad check and in a serial rerun.

---

\## CI failure

- **Node:** `tests/axe/test_axe_chop_batch_replay.py::test_clan_cancellation_during_launch_settles_current_and_stops_next`

Both chop-batch cancellation tests failed in the broad check and reproduced serially on the unchanged tree: a canceled batch retained a dispatching member and the replay callback did not raise.

## Notes

[2026-11-18T18:03:28Z · sase-1tj.land] Landing triage of sase-1tj.1 PROPOSED FOLLOW-UP note #2: its older check c8fbf549a33e3fd56ae2869a4674661a reported the replay/store cancellation nodes KNOWN. At primary fbfaf07123 (contains companion 4e5c1b9730), both exact nodes now pass in a serial run together with the other three reported nodes and all 13 unscanned-write tests (18 passed in 6.55s). The intended crossing-launch settlement contract is preserved; no new task or fresh failure corroboration is warranted.

[2026-11-19T01:02:23Z · 1e6--1] RECOVERY NOTE: just check ToolRun 9e7a2c93c629eec853e9c60905aa96af failed tests/axe/test_axe_chop_batch_recovery.py::test_older_generation_does_not_cancel_a_batch_without_recorded_generation on this painted-tree workspace. Root cause: sase_core_rs.chop_batch_generation_matches returns True for reused-clan / run-new-clan (created_at 2026-11-18T12:00:00Z, no recorded generation) when killing generation 20261117_120000; the Python fallback would return False because the kill predates the batch. Applied a conservative sase-side veto in _generation_matches so a Rust True still runs that Python policy. The current core pin still misses the veto; update chop_batch_generation_matches there so the wrapper can go back to trusting a Rust True.

[2026-11-19T11:06:25Z · 1e9--code] Wrapper cleanup landing on this turn: _generation_matches now returns bool(chop_batch_generation_matches(...)) with no try/except, veto, or Python fallback. Deleted _scoped_clan_generations, _unrecorded_older_generation, _older_generation_predates_batch, _batch_started_at, and _generation_started_at. Removed hasattr skip guards from the two rust binding tests. Rebased onto origin/master 5207279641 after 150fce3735 already retired the sase-1tc.3.1 epic-symbol rows (sase-1tc.3 and sase-1tc.3.1 are closed). Focused chop suites passed, including the three sase-1tm nodes. Close this task after the wrapper commit is on origin/master.

[2026-11-19T11:31:05Z · 1ea--code] Closeout evidence: original nodes test_clan_cancellation_during_launch_settles_current_and_stops_next and test_cancellation_priority_and_reconcile_selection pass on the paired primary/core contract 4e5c1b9730 (note #1). The +1 node test_older_generation_does_not_cancel_a_batch_without_recorded_generation is fixed by core 6f8f016e and pin move 5467217dd0. This follow-up commit removes the sase-side veto so the wrapper trusts core chop_batch_generation_matches. A serial focused run on the final tree passed all three nodes, within 64 passing tests across the six chop/cancellation suites. sase tool run check 2886ed157e17a3680cd65cc611971cf6 succeeded with exit 0.

## +1 Evidence

> **+1** by `sase-1t3.10.1.land` · 2026-11-18 12:54:41 EST
> **Observed since:** 2026-11-18 11:11:40 EST
>
> Independent observation during sase-1t3.10.1 landing: check ToolRun 6b3ba7450a20b7f13a341f55e64a1f40 failed the chop replay/store cancellation nodes; both reproduced serially on unchanged primary fbc1e34fbc with linked core 98a22b79. Causal diagnosis: core 98a22b79 intentionally preserves dispatching members during clan cancellation so a crossing launch can settle, allowing acknowledge_launch afterward. Fresh origin review found companion primary 4e5c1b9730 already changes both exact failing tests to expect successful settlement and launched status, with the matching core pin. This corroborates an older-primary/newer-core mismatch; recheck paired revisions before reverting the intended cancellation contract.
>
> **References:** file:explicit:5a1946d926ef97e2b7ce4d60

> **+1** by `sase-1t3.13.1.land` · 2026-11-18 19:54:37 EST
> **Observed since:** 2026-11-18 18:50:38 EST
>
> Independent reproduction on primary HEAD 571f8c61ce2d849726b755dfec447ecdd5f6984b with sase-core pin b1a0363997eb8150f8db8a425b83564faf5101f3: ToolRun 5e0a93f77c4e2b8dc8d6c2d347b0980f failed tests/axe/test_axe_chop_batch_recovery.py::test_older_generation_does_not_cancel_a_batch_without_recorded_generation, and ToolRun fa3de9e517308a662305410923ea6724 reproduced it unchanged. The batch has created_at 2026-11-18T12:00:00Z and no recorded generation, yet cancellation for 20261117_120000 returns run-new-clan. This is a distinct assertion path in the same generation-cancellation contract already tracked here; none of this task’s ACE latency paths are changed.

## References

- file:explicit:555cbeffb7d71f78742413d6
- file:explicit:5a1946d926ef97e2b7ce4d60

## Lineage

```mermaid
flowchart TD
    n0["sase-1tm: Chop batch cancellation leaves dispatching members live after generation cancellation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ea--code][1] | Confirm approved task closeout evidence was recorded | 2 |
| read-by | [agent:sase-1t3.10.1.land][2] | Need duplicate reports and resolution context for four deterministic cancellation failures | 1 |
| read-by | [agent:sase-1t3.land][3] | Candidate duplicate for a sase-1t3 landing follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ea.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1t3.10.1.land.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t3.land/README.md

<!-- sase:referenced-by:end -->
