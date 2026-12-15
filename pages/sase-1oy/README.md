# Bead: sase-1oy — test\_sudo\_answer\_defers\_after\_long\_lock\_timeout\_and\_reclaim\_settles\_later settles instead of deferring when the lock holder self-releases under load

[Bead Pages](../README.md) / sase-1oy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1oj.land` · **Size:** small
**Created:** 2026-10-27 13:08:08 EDT · **Closed:** 2026-11-17 11:03:12 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1oj.4][1] | Phase whose check run (ToolRun 5721d601) first proposed this unmatched sudo settlement failure |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1oj/sase-1oj.4.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/test_sudo_ledger_settlement.py::test_sudo_answer_defers_after_long_lock_timeout_and_reclaim_settles_later`
- **Repro:** `sase tool run check (loaded parallel lane)`

Proposed by sase-1oj.4 note #1 (PROPOSED FOLLOW-UP: "the remaining sudo settlement timeout has no matching bead found"); triaged by the sase-1oj land agent.

**Observations (machine-local ToolRun failure group c0d9ad62…, `check / test (scoped)`):** 3 failing `just check` runs across 2 agents and 2 workspaces between 2026-10-24 and 2026-10-26, including ToolRuns `5721d601c1ba2453537c837556798089` (sase-1oj.4) and `e4eb24b4a49956722b5849e1666692f0`. In both inspected logs the call phase took ~63 s and failed at `tests/test_sudo_ledger_settlement.py:370`:

\```
>       assert payload["settlement"] == "deferred"
E       AssertionError: assert 'settled' == 'deferred'
\```

**Passes serially:** `pytest tests/test_sudo_ledger_settlement.py` passed on master 8d41b72218 (apollo, load ~8) during the sase-1oj landing.

**Likely root cause:** the helper thread holds the gate follow-up lock only until `release_lock.wait(timeout=2)` expires, then releases it on its own. Under a loaded parallel lane `_apply_sudo_receipt` reaches its lock attempt more than 2 s after `lock_held` is set (the whole call took 63 s). The lock is free by then, so settlement completes as `settled` instead of `deferred`. Suggested fix: keep the holder until the test explicitly sets `release_lock`, with a generous safety timeout (e.g. 60 s), and keep the existing `join`/`is_alive` assertions. Do not weaken the `deferred` assertion.

## Notes

[2026-10-27T19:17:59Z · sase-1oj.land] Additional evidence (sase-1oj.land, ToolRun f1d9663eb6f33d3f035b188623f8d759, full-lane escalation of just check on master 8d41b72218 under load ~16): this node failed again, and its sibling tests/test_sudo_ledger_settlement.py::test_sudo_answer_waits_for_concurrent_reclaimer_without_failure failed in the same run. Both use the same short-timeout lock-holder thread pattern. Check the sibling for the same self-release race when fixing.

[2026-11-03T16:23:16Z · sase-1r2.3] TAKEN OVER by sase-1r2.3: no live owner found; Master Gate run 415881 on 2026-11-03 reproduced this lock-holder self-release failure under load. I will keep the holder synchronized with the test's release event and verify under the blocking lane.

[2026-11-17T16:03:12Z · 1dg] Backlog triage: 26b50ca525 changed the lock holder to release_lock.wait() (the bead's suggested fix for the self-release race); 4a7ce0f330 bounded the sibling reclaimer test. All +1s predate the fixes.

## +1 Evidence

> **+1** by `sase-1p1.land` · 2026-10-28 12:03:56 EDT
> **Observed since:** 2026-10-28 11:38:34 EDT
>
> Footprint phase sase-1p1.12--b observed this node fail as NEW in just check (assert settled == deferred; touched=false; ToolRun witness fc0af6fd52c7e17438adc338aeb29e5b) on 2026-10-28 while its tree changed only Footprint export/import files. Reported via the sase-1p1 land agent's follow-up triage.

> **+1** by `sase-1pu.5.1.5.land` · 2026-11-01 14:06:29 EST
> **Observed since:** 2026-11-01 13:01:26 EST
>
> Independent reproduction on sase-1pu.5.1.5 tale workspace 13: sase tool run check e1f6b07ae4b3cd6b69c3d9f10f78f10f (scoped lane, 59580 passed, 17 skipped) failed NEW at tests/test_sudo_ledger_settlement.py:370 assert 'settled' == 'deferred'. Triage: touched=false, possible_owners empty, signature c0d9ad62451c20b279c12f214275ce3e323f3866e959e8e12e40ae622b98999c. Serial rerun of the same node on this dirty published-state-repair tree passed in 3.63s. Tree changed only agents_sync publication-state repair files; locator_paths is the sudo test only.

> **+1** by `ce` · 2026-11-04 17:41:45 EST
> **Observed since:** 2026-11-04 15:35:16 EST
>
> Independent recurrence during approved Codex parser implementation on HEAD 34b09fa219b5e4fd07f5d1e45166c4d40431b426, ToolRun da5474658f5a1ca37b10d0d7f368379d; 59979 passed, 9 failed, 32 skipped. The sibling test_sudo_answer_waits_for_concurrent_reclaimer_without_failure failed in the seven-worker full lane and was classified FLAKY by ToolRun triage. The full assertion and thread evidence are attached; no sudo source was changed.
>
> **References:** file:explicit:3727ef9b3441f725f36d89a4

> **+1** by `sase-1qz.6.1.land` · 2026-11-06 11:27:05 EST
> **Observed since:** 2026-11-06 11:04:31 EST
>
> Landing triage of PROPOSED FOLLOW-UP from sase-1qz.6.1.2 note #1: test_sudo_answer_waits_for_concurrent_reclaimer_without_failure failed in ToolRun 42c36b107eb535542ec71203ffbcb7d0 and reproduced on the clean base in ToolRun 54e0885b2c117b4229c94b90155f83c4 (2026-11-03); unrelated to the hijack-recovery diff. Recorded by the sase-1qz.6.1 land agent.

> **+1** by `sase-1qz.land` · 2026-11-07 05:09:38 EST
> **Observed since:** 2026-11-07 04:20:06 EST
>
> Epic sase-1qz phases saw the sudo ledger settlement/reclaimer tests fail: sase-1qz.1 reported both sudo settlement tests failing identically on clean base 4dc226bdea (2026-11-02), and sase-1qz.4 saw test_sudo_ledger_settlement defer/wait fail under full-check load, passing on solo retry. No hijack code overlap.

## References

- file:explicit:3727ef9b3441f725f36d89a4

## Lineage

```mermaid
flowchart TD
    n0["sase-1oy: test_sudo_answer_defers_after_long_lock_timeout_and_reclaim_settles_later settles instead of deferring when the lock holder self-releases under load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:ce][1] | Deduplicate full-suite panel, import-budget and sudo failures before recording evidence | 1 |
| read-by | [agent:research.30.grk][2] | Need leftover high-priority seeds named by epic 5 and the unapproved epic 6 draft | 2 |
| read-by | [agent:research.4a.grk][3] | Need full candidate descriptions to rank unowned post-1ra work | 3 |
| read-by | [agent:sase-1qt.land--4][4] | Refresh epic 6 ranking against current open tasks | 1 |
| read-by | [agent:sase-1qz.6.1.2][5] | Check existing tracking for the reproduced sudo reclaimer failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.ce.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qz.6.1.2/README.md

<!-- sase:referenced-by:end -->
