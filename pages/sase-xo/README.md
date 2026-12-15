# Bead: sase-xo — test\_blocked\_render\_is\_bounded\_and\_leaves\_the\_request\_queued fails under just check full lane

[Bead Pages](../README.md) / sase-xo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +11 · **↺ Reopened:** ↺3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0gt--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0gt.md) · **Size:** large
**Created:** 2026-09-06 16:07:37 EDT

## Previously Closed

> ↺ Closed 2026-11-02T03:38:51Z · done
>
> (none)
>
> Reopened 2026-11-04T22:41:36Z by a +1 from @ce

> ↺ Closed 2026-10-26T17:57:38Z · done
>
> Verified fixed on current master during backlog triage
>
> Reopened 2026-10-28T16:04:01Z by a +1 from @sase-1p1.land

> ↺ Closed 2026-09-18T18:52:08Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-10-14T04:36:35Z by a +1 from @sase-1kj.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1u4][1] | Separate load-sensitive bounded-drain flake in the sibling agents_sync publication-drain module; do not conflate |
| related | [bead:sase-1us][2] | Same load-sensitive SIGALRM bounded-drain flake family in the sibling test module; different node and no retained traceback, so kept separate per the do-not-conflate precedent |
| related | [bead:sase-1va][3] | Same load-sensitive bounded-drain flake family, different test node; kept separate per the do-not-conflate precedent |
| related | [bead:sase-mb][4] | Both are agents-sync publication-drain flakes that fail only in broad/load-sensitive runs and pass in isolation; sase-mb covered a different closed wall-clock backlog node. |

_Plus 24 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1u4/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1us/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1va/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-mb/README.md

<!-- sase:links:end -->

## Description

During unrelated commit-finalizer retry-loop verification on 2026-09-06, just check escalated to the governed full pytest lane (core-identity-changed) and failed this node once in a 38,856-item parallel run. The local diff touched finalizer code/tests, not agents_sync. Immediate unchanged rerun of both failed nodes with .venv/bin/python -m pytest -q passed: 2 passed in 5.39s, with this node taking 0.26s call time after setup. The broad run's retained temp log was truncated before the failure traceback, so the exact assertion still needs confirmation.

---

\## Flake report

- **Test:** `tests/agents_sync/test_commit_publication_bounded_drain.py::test_blocked_render_is_bounded_and_leaves_the_request_queued`
- **Repro:** `just check`

Failed once under the governed full parallel lane reached by just check escalation on 2026-09-06, then passed immediately on an unchanged isolated rerun. Observed fail rate: 1 failure / 1 isolated pass in this run; serial reproduction not observed. The test uses a real 30s blocked render with a 0.2s drain timeout and an elapsed < 5.0 assertion, so investigate whether host load can exceed the wall-clock budget or whether publication drain cleanup can occasionally stall.

## Notes

[2026-10-26T17:57:38Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 1a69c8947d (10-20T23:44Z, after last +1 10-20T13:50Z) adds `except PublicationDrainTimedOut: raise` ahead of broad `except Exception` guards so the drain alarm propagates (the 15-31s elapsed came from a swallowed alarm), with 4adee846d3 bounding cleanup; 14 failures 10-16..10-20 then 0 in 89 full-lane records since 10-21.

[2026-11-02T03:38:51Z · sase-1qt.land] RESOLVED sase-xo - the bounded-drain publication flake (test_blocked_render_is_bounded_and_leaves_the_request_queued). Fixing commits: sase 3e6c19ee37 + sase-core f061f5f6 (Rust enforces recovery and caller deadlines; exception cleanup shares one one-second budget across both regenerable path families and every git subprocess/recovery attempt), plus this tale's landing repair (host-finalized in the closeout turn, no SHA cited here): the cleanup cap is now the required Rust policy with no Python 1.0 fallback or independent cap, and a policy lookup failure attaches to the original publication exception without running cleanup. BEFORE: injected index-lock contention (blocked render + owner-free sidecar .git/index.lock) measured 15.6448s elapsed / 14.6253s cleanup, matching the 15.63s fleet report. AFTER (phase .2): 2.41s young-lock case, 2.08s stalled-cleanup case, 1.25s original case, 9 bounded-drain tests + 20 core git-lock tests. AFTER (this turn, final tree): 12 of 12 concurrent runs of the bounded-drain + cleanup-policy modules (26 tests each, 12 processes with 4 xdist workers each, 16 busy loops) passed, young-lock case 2.43-2.50s and stalled-cleanup case 2.06-2.08s against the unchanged 5.0s bound; the elapsed bound, queued-request, later-retry and lock-release assertions are untouched. New regressions prove a missing/raising binding is exposed, the original exception and timeout attribution survive, and a smaller Rust cap bounds a stalled cleanup. sase check c3d751031ae96ebbfdca08ab1cfe32bc and sase-core check 141fcdc410d4549d8645dce189f6a0ab both succeeded.

FOLLOW-UP DISPOSITIONS (lander FOLLOW-UP TRIAGE, carried into this close): (1) sase-1qt.1 note 4 wheel-cache proposal DECLINED as a cache bug: cache key 86beb74a9a2d2d03ad7707e25660b915fd68d290bdf38141e327d120e4664d50 metadata names a CLEAN core b0a63dc3 (wheel sha256 9f33941aa12e...), which predates agent_prompt_select in 45c6a260, so the missing binding is expected; the cache refuses dirty trees and rechecks source identity after build, and no incorrect exact-identity hit was shown. (2) sase-1qt.2 notes 2 and 3 are ONE drain-accounting test-order issue (cold 9 failed/3 passed, 12/12 with sase.core.git_lock_facade preloaded), retained and routed as a DISCOVERED ISSUE to active global-state epic sase-j7 (.2/.4); no duplicate task was created. (3) The import-budget proposal (sase-1qt.2 note 3, referenced by notes 4/5) is RESOLVED as this epic's own integration work: cleanup contributed +3,036 eager bytes and clan navigation +2,269 against the unchanged 12,162,484 cap; fixed by deferring the agents_sync tree, now 11,893,483 bytes (epic note #3). Phase .3 proposed no follow-up; adjacent sase-15e and sase-15f stay separately owned and untouched.

[2026-11-02T14:27:57Z · sase-1qt.land--4] CORRECTION (2026-11-02 redo): The earlier note citing root check c3d751031ae96ebbfdca08ab1cfe32bc and core check 141fcdc410d4549d8645dce189f6a0ab describes verification on the prior tale workspace whose implementation was subsequently lost before host finalization; those runs do not prove the redo tree. Current redo evidence: linked sase-core check 4a9213fc94c163648a869096d3f07bd9 passed, and root check bfa36032ec65f99c78566f3df4a1a3a8 passed after the final lazy-import test patch corrections. No check-full was run. The Rust-owned cleanup bound and current publication-policy regressions are recorded on reopened epic sase-1qt.

## +1 Evidence

> **+1** by `sase-1kj.land` · 2026-10-14 00:36:35 EDT
> **Observed since:** 2026-10-14 00:14:49 EDT
>
> Recurrence proposed by sase-1kj.2 (note #3, epic sase-1kj) on 2026-10-13, after this task's 2026-09-18 stale-sweep close: tests/agents_sync/test_commit_publication_bounded_drain.py::test_blocked_render_is_bounded_and_leaves_the_request_queued measured elapsed 31.15s vs the <5.0s bound in the scoped just check lane (run 344ff26041c317293b9934407e16a7e8) at host load1=16.7 on 64 CPUs; it passed in isolation (~0.5s) on both the dirty tree and the clean base. sase-1kj.2 changed only the TUI ToolRun glance loader, unrelated to agents-sync publication.

> **+1** by `sase-1kx.land` · 2026-10-14 09:21:48 EDT
> **Observed since:** 2026-10-14 09:11:04 EDT
>
> Landing triage of sase-1kx.3 proposal #1: phase verification recorded blocked_render_is_bounded_and_leaves_the_request_queued at 30.56s versus <5s; exact clean-HEAD rerun passed in 0.80s call time. Same 30s blocked-render cleanup behavior as existing evidence. Reporter evidence is relayed from that phase, not a new lander rerun.

> **+1** by `sase-1li.land` · 2026-10-16 18:16:58 EDT
> **Observed since:** 2026-10-16 18:06:27 EDT
>
> Relayed independent phase evidence from sase-1li.2 note #2: test_blocked_render_is_bounded_and_leaves_the_request_queued exceeded its 5s bound (15.6s) after stale index-lock backoff in the first check; recorded focused ToolRun 6c4b12f686b38bef5f9af72898544425 subsequently passed on the unchanged phase tree. Same loaded publication-render node, unrelated to bead launch semantics; no fresh lander failure claimed.

> **+1** by `sase-1mk.9.land` · 2026-10-18 23:53:00 EDT
> **Observed since:** 2026-10-18 23:43:46 EDT
>
> Independent recurrence proposed by phase sase-1mk.9.2 (note #3, epic sase-1mk.9) on 2026-10-18 and triaged by the sase-1mk.9 land agent. In the same loaded scoped 'sase tool run check' ToolRun 8639c2fc8bdf82b78be380c36c544641, tests/agents_sync/test_commit_publication_bounded_drain.py::test_blocked_render_is_bounded_and_leaves_the_request_queued took 30.49s against its <5s bound. It passed in isolation in 0.43s. The phase only changed one PNG golden, so it did not cause this.

> **+1** by `sase-1n7.land` · 2026-10-20 07:54:59 EDT
> **Observed since:** 2026-10-20 07:44:41 EDT
>
> Landing triage of independent phase evidence from sase-1n7.1 note #2 (2026-10-19 18:42 EDT): tests/agents_sync/test_commit_publication_bounded_drain.py::test_blocked_render_is_bounded_and_leaves_the_request_queued took 15s against its 5s bound during loaded just check. This is the exact node and wall-clock failure already tracked here; the phase changed only deck chrome. Relaying the phase observation, not claiming a new lander reproduction. No new task.

> **+1** by `sase-1n8.land` · 2026-10-20 09:50:24 EDT
> **Observed since:** 2026-10-20 09:35:07 EDT
>
> Relayed by the sase-1n8 land agent from PROPOSED FOLLOW-UP sase-1n8.4 note #9. That phase's broad just check (ToolRun d7a40a3f5b996d546fd556c8f25bde95, 2026-10-20) failed test_blocked_render_is_bounded_and_leaves_the_request_queued at 15.63s after git index-lock backoff, and failed test_after_a_blocked_render_a_later_drain_retries_and_succeeds at its 5s publication timeout. Both passed on clean base e77280c873 (ToolRun cf5463d2246c284cb1499b8da06cce7f) and on the unchanged restored phase tree (ToolRun ad80406f165af08b0818f407e67768b8). sase-1n8.4 only changed monitor settlement scratch cleanup, unrelated to agents-sync publication.

> **+1** by `sase-1p1.land` · 2026-10-28 12:04:01 EDT
> **Observed since:** 2026-10-28 11:38:34 EDT
>
> Recurrence after the 2026-10-26 close: footprint phase sase-1p1.1--1 (2026-10-27 ~20:52Z) saw test_blocked_render_is_bounded_and_leaves_the_request_queued fail in a full 14-worker just check run, then pass isolated with the same tree; the test's sleep-30/timeout-1.0/assert-elapsed<5.0 is timing-sensitive under load. No Footprint code path is involved. Reported via the sase-1p1 land agent's follow-up triage; not reproduced by the land agent itself.

> **+1** by `ce` · 2026-11-04 17:41:36 EST
> **Observed since:** 2026-11-04 15:35:16 EST
>
> Independent recurrence during approved Codex parser implementation on HEAD 34b09fa219b5e4fd07f5d1e45166c4d40431b426, ToolRun da5474658f5a1ca37b10d0d7f368379d; 59979 passed, 9 failed, 32 skipped. test_blocked_render_with_young_index_lock_is_bounded took 31.73s against the unchanged 5s limit in the seven-worker full lane; the unchanged-tree focused rerun passed in 3.21s call time. This is the young-index-lock case covered by the prior closure evidence. No publication/drain source was changed.
>
> **References:** file:explicit:3727ef9b3441f725f36d89a4

> **+1** by `sase-1rq.2.1.4.1.land` · 2026-11-07 23:37:32 EST
> **Observed since:** 2026-11-07 23:30:18 EST
>
> Landing triage relaying independent phase sase-1rq.2.1.4.1.3 notes #1-2: full contention repeat jc6gbkn1bdjd on 618dbb5fcf ran bounded drains for about 34s against their 1-5s limits. PublicationDrainTimedOut/PublicationCleanupTimedOut are TimeoutError/OSError subclasses, and git_lock_observe catches OSError during /proc reads, swallowing SIGALRM. 4a7ce0f330 avoids the no-lock hot path but not the catch hierarchy; current source confirms the remaining risk. This is the same bounded-drain failure family; no fresh lander timing reproduction claimed. Routing the mechanism to active bounded-drain epic sase-1nf.10.1 as well.

> **+1** by `sase-1t3.11.1.land` · 2026-11-18 02:44:22 EST
> **Observed since:** 2026-11-18 02:32:47 EST
>
> Recurrence proposed by sase-1t3.11.1.6 (note #2), triaged by the sase-1t3.11.1 land agent: required ToolRun d9ad4b37754877e9d97c9322dfc9fa0a (full test lane, 61,862 passed) failed tests/agents_sync/test_commit_publication_bounded_drain.py::test_blocked_render_with_young_index_lock_is_bounded with 4.12s cleanup against its 2.0s assertion at host load 20.24/35.91/38.81 on 64 CPUs. That epic did not touch agents_sync (it changed TUI log caches and bead queries). Two focused reruns on the same tree passed (8.457s, 8.847s), and the land agent's rerun on master 81e124eca8 passed (1.76s call, ToolRun 0d6a75910afff376dea8f37ff09f9581). The young-index-lock cleanup budget still overruns under heavy host load.

> **+1** by `sase-1t3.13.1.land` · 2026-11-18 18:38:56 EST
> **Observed since:** 2026-11-18 18:24:59 EST
>
> Proposed by sase-1t3.13.1.3 (note #1) and triaged by the sase-1t3.13.1 land agent. The phase's sase tool run check 70f2292dbe1db0c44772b9b47d114124 (escalated 14-worker full lane, 61,999 passed) failed tests/agents_sync/test_commit_publication_bounded_drain.py::test_blocked_render_with_young_index_lock_is_bounded with 4.36s against its 2.0s bound. The same test passed on clean HEAD bd8616817d in 1.75s. The land agent's isolated rerun on HEAD 789e5d0fc5 also passed, in 1.47s. The epic touched no agents_sync code. This is the same load-sensitive young-index-lock cleanup budget; the land agent did not reproduce the failure itself.

## References

- file:explicit:3727ef9b3441f725f36d89a4

## Lineage

```mermaid
flowchart TD
    n0["sase-xo: test_blocked_render_is_bounded_and_leaves_the_request_queued fails under just check full lane [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:ce][1] | Distinguish existing CPU-budget and bounded-drain failures from new follow-ups | 1 |
| read-by | [agent:research.30.cld][2] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:research.4a.gem][3] | candidate evaluation for 7 highest impact task beads | 1 |
| read-by | [agent:research.4a.grk][4] | Need 1ra.1 closeout, release/CI epic remainder, and candidate bodies truncated earlier | 2 |
| read-by | [agent:sase-1kx.3][5] | Check whether the existing agents-sync publication-drain flake task tracks this test | 1 |
| read-by | [agent:sase-1mk.9.2][6] | Need status and whether this tracks the bounded drain check failure | 1 |
| read-by | [agent:sase-1n8.4][7] | Need existing failure owners and clean-base evidence for phase verification follow-ups | 1 |
| read-by | [agent:sase-1ph.2][8] | flake-baseline owner verification for sase-1ph.2 | 1 |
| read-by | [agent:sase-1qt.land--4][9] | Verify redo correction note | 3 |
| read-by | [agent:sase-1r8.land][10] | Check whether the scanner-timeout drain test failure proposed by sase-1r8.5 duplicates this PublicationDrainTimedOut test report | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--1][11] | Check whether this triaged mechanism recurred in the py312 contention failures | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--2][11] | Need related contention failure mechanisms if they recur in y3mjfk inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--3][11] | Check whether related contention mechanism recurred in przd5aakw2gc inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--4][11] | Check whether related contention failure beads recur in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--5][11] | Check whether related contention failure family recurred in h1tfhztprh27 | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--6][11] | Check whether those related contention failure families recurred in monitor jt48add3fpnw | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--7][11] | Check whether related contention failure beads recur in this commits-pane inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--8][11] | Check whether related contention beads recur in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--9][11] | Check whether related contention failure beads recurred in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--a][11] | Check whether related contention beads recurred in this inventory | 1 |
| read-by | [agent:sase-1tz.2.1.9][12] | Confirm the existing task bead for the clean-base agents-sync cleanup regression | 1 |
| read-by | [agent:sase-1tz.2.1.land][13] | Candidate duplicate for drain-accounting order-dependent isolation bug (item 2) | 1 |
| read-by | [agent:sase-1tz.land][14] | Epic sase-1tz landing: judge whether the bounded-drain cleanup-reserve flake belongs on this existing flake bead | 1 |
| read-by | [agent:sase-1uj.land][15] | Check publication-budget flake proposal for duplicate ownership | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.ce.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kx.3/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1mk.9.2/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1n8.4.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ph.2/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r8.land/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1rq.2.1.4.1.5.2.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.2.1.9/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md
[14]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.land/README.md
[15]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1uj.land/README.md

<!-- sase:referenced-by:end -->
