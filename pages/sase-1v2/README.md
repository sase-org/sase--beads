# Bead: sase-1v2 — test\_auto\_refresh\_merge\_live\_hints\_and\_warmup\_release\_obsolete\_payloads leaked a FinalizerInventoryWorkerResult once in a scoped check

[Bead Pages](../README.md) / sase-1v2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +9
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ux.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md) · **Size:** large
**Created:** 2026-11-22 15:36:40 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1v5][1] | Both touch live-hint refresh tests, but this report is a deterministic missing-field failure rather than the recorded GC leak flake. |
| related | [bead:sase-1vx][2] | sase-1v2 evidence suggests the Textual thread-worker active_worker context pin may also explain this node's SAVEALL Strip/FIFOCache residue (unproven) |

_Plus 20 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1v5/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vx/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1ux.4 (PROPOSED FOLLOW-UP note #4) of epic sase-1ux; filed by the sase-1ux land agent. The phase's recorded check 033db6ea7cbd381ea400582027fd159a classified the node NEW (no owner): the test's obsolete-payload GC assertion found one leftover FinalizerInventoryWorkerResult. The phase judged the leftover to be file-completion GC unrelated to row-signals. A local rerun by the phase passed, and three serial reruns by the land agent at 1d4f456f41 plus an uncommitted doc edit all passed (17-27 s each).

---

\## Flake report

- **Test:** `tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`
- **Repro:** `sase tool run check (scoped lane, parallel); serial: .venv/bin/python -m pytest tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`

1 failure in the scoped check ToolRun 033db6ea7cbd381ea400582027fd159a (2026-11-22, leftover FinalizerInventoryWorkerResult after warmup release); 1 phase rerun passed; 3/3 serial land-agent reruns passed. Fail rate roughly 1 in 5 observed runs; not reproduced serially.

## Notes

[2026-12-02T15:34:13Z · sase-1wd.land] FOLLOW-UP TRIAGE from sase-1wd.4 note #2: ToolRun 8fb9702e9391b9623b5031a2c2522ff0 hit test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads; the phase reported an isolated pass. This is the existing exact-node GC flake. No new task and no +1: triage already named this bead as possible owner, and the lander has not independently reproduced it.

[2026-12-02T17:06:43Z · sase-1we.land] FOLLOW-UP TRIAGE from sase-1we.2 note #1: the phase reported the exact warmup GC node failing in ToolRun 65c337cf0a2d1d1f691f3c1137c1667e and passing on an isolated unchanged-tree rerun. Existing exact-node task; no duplicate created and no +1 because the phase triage already named this owner and the lander has not independently reproduced it.

[2026-12-04T13:10:48Z · sase-1wi.land] FOLLOW-UP TRIAGE from sase-1wi.2 note #1 and sase-1wi.3 note #1: both phases reported the exact refresh-warmup GC node failing under just check, with isolated passes reported by phase .2; phase .3 triage explicitly named sase-1v2 as KNOWN. Existing exact-node flake predates this epic. No new task or +1: this lander has no independent reproduction and the phase triage already named this owner.

[2026-12-12T08:45:55Z · sase-1x4.land] FOLLOW-UP TRIAGE from sase-1x4.10 note #1: the phase reported this exact node failing in sase tool run check and on one targeted rerun (leftover FinalizerInventoryWorkerResult). The sase-1x4 land agent reran it isolated at 36ef1ab160 and it passed (15.6 s). Existing exact-node flake that predates sase-1x4; no new task and no +1 because the lander has not independently reproduced it.

[2026-12-12T13:39:29Z · sase-1x4.11.land] FOLLOW-UP TRIAGE from sase-1x4.11.5 note #3: check ToolRun 6d1728c2e2029b7b0751b6e6d10ac2d7 (scoped lane, pytest lease 14, load1 about 20-33) failed this exact node with one leftover FinalizerInventoryWorkerResult; the isolated rerun on clean HEAD passed. Existing exact-node flake, so no new task, and no +1 because the sase-1x4.11 land agent did not reproduce it.

## +1 Evidence

> **+1** by `toobig-ao.agent_session_members.0` · 2026-11-24 11:56:32 EST
> **Observed since:** 2026-11-24 11:13:22 EST
>
> Independent reproduction during session-model split verification: ToolRuns 141f8a083b1a5817c760634433084a39 and 1a1546de3afdf9ec321fa24d29015ac both failed the same scoped-check node with one leftover FinalizerInventoryWorkerResult in _sase_garbage(report). The second run passed collection of the retargeted session tests (11,189 passed) and reproduced only this assertion. The refactor does not touch the completion-worker module or this refresh test.

> **+1** by `sase-1vb.land` · 2026-11-26 12:39:18 EST
> **Observed since:** 2026-11-26 12:28:23 EST
>
> sase-1vb land agent (proposed by phases sase-1vb.3 note #1, sase-1vb.4 note #1, sase-1vb.6 note #6): same node, same single leftover FinalizerInventoryWorkerResult. Full CI 45849428321 on master 1e017d0def failed it in BOTH test (3.13) job 140019756366 and test (3.14) job 140019756624; earlier Full CI 45453166231 (2 shards) and 45533670549 (1 shard) and Master Gate 45708567744 hit it too, so it is now the dominant Full CI red. Phase sase-1vb.4 (commit 5db9dbf33b) already made the drain wait for prompt-inventory delivery + applied state; the residue it proved is upstream: textual Worker._run does active_worker.set(self) and discards the token, so for thread workers the set lands in the pooled asyncio_N executor thread's persistent context (CPython 3.14 Thread._context) and pins the finished Worker -> _result until a later thread worker on that pool thread overwrites it mid-window, freeing the cycle under SAVEALL (gc.get_referrers chain ended at thread asyncio_1 _context var active_worker). Fix belongs in Textual (token + reset in Worker._run/_run_threaded) or an in-repo shim that clears active_worker after thread-worker completion. tests/ace/tui/test_countdown_tick_gc.py Strip/FIFOCache SAVEALL failures may share this mechanism (unproven).

> **+1** by `sase-1vd.land` · 2026-11-26 19:15:03 EST
> **Observed since:** 2026-11-26 18:20:52 EST
>
> sase-1vd land agent (proposed by phase sase-1vd.2 note #1): same node failed in sase-1vd.2's scoped check and one grouped rerun, then passed solo twice. It reproduced again in the land agent's sase tool run check 8df1ff7a71078558549a3415646c1d1e (scoped lane escalated to 63,796 tests, load1 peak ~119) on master a29a587104 plus a qa_markdown/docs-only diff, and passed in an isolated rerun on the same tree. sase-1vd touched no refresh or warmup code.

> **+1** by `1hb--code` · 2026-11-27 14:31:33 EST
> **Observed since:** 2026-11-27 12:53:48 EST
>
> Independent reproduction in sase tool run check 207e3123deeb63f052eb1d7f3f587184 (scoped lane). Same leftover FinalizerInventoryWorkerResult in _sase_garbage(report). Isolated rerun of this node passed in 16.87s. Diff does not touch refresh warmup or file-completion workers.

> **+1** by `1iu--code` · 2026-12-02 04:57:49 EST
> **Observed since:** 2026-12-02 03:42:18 EST
>
> Observed since: 2026-12-02. Independent reproduction in sase tool run check 703aa3679b7f2a6adad233bc7a701539 (scoped lane): leftover FinalizerInventoryWorkerResult. Isolated pytest of the node passed in 17.43s. This tree only adds runner plugin entry-point snapshots; it does not touch refresh warmup or file-completion workers. A later sase tool run check bdbf00bad9cd6b1ba4012dbf7e886a60 passed.

> **+1** by `1k3--code` · 2026-12-04 14:19:58 EST
> **Observed since:** 2026-12-04 13:04:42 EST
>
> Independent reproduction during prompt auto-pair verification: parallel scoped check ToolRun a890cf323e0294871ecae07c63b6e0f3 failed this exact node with one leftover FinalizerInventoryWorkerResult. The subsequent full check ToolRun aced3c58029e9d8acbfa75250125d698 passed, and a serial rerun on the corrected tree passed (1 passed in 16.94s); the intervening changes touched only the new prompt-pair regression tests. One parallel failure, then two passes including one serial; not reproduced serially. This change does not touch refresh warmup or completion-worker code.

> **+1** by `sase-1xa.land` · 2026-12-12 12:33:30 EST
> **Observed since:** 2026-12-12 12:22:47 EST
>
> Seen by epic phase sase-1xa.3 on 2026-12-12: the only failure in check run eebbcfe6823df8fa44a4a6df144259e3 (1 failed, 64783 passed), leaking one FinalizerInventoryWorkerResult. The phase agent reproduced it on a clean worktree of base 7ea3c61c27 (1 of 12 runs, same leaked type) and in 1 of 5 runs on its own tree, so the phase change did not cause it.

> **+1** by `sase-1xx.land` · 2026-12-14 10:04:01 EST
> **Observed since:** 2026-12-14 09:24:30 EST
>
> Hit twice more while epic sase-1xx was built: sase-1xx.3's check run 65301e7cb296bd9203cbf6718381647a leaked one FinalizerInventoryWorkerResult (1 failed, 65461 passed; 3 of 3 reruns alone passed), and sase-1xx.5's check run 68fb21211d85457197d2049fe1a24cf6 plus 1 of its 3 isolated reruns. Neither phase touched live-hint refresh code.

> **+1** by `1mo--code` · 2026-12-14 17:28:08 EST
> **Observed since:** 2026-12-14 16:47:18 EST
>
> Independent reproduction in sase tool run check a6c85074741292679b6cc6677932a5c5 (scoped lane, 2 failed, 65958 passed): same node, same single leftover FinalizerInventoryWorkerResult. Passed 5 of 5 when rerun alone on the same tree. The change under test only touches Alt+F key naming in the prompt composer and terminal parser, not refresh warmup or completion workers.

## Lineage

```mermaid
flowchart TD
    n0["sase-1v2: test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads leaked a FinalizerInventoryWorkerResult once in a scoped check [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1fj--code][1] | Check whether the repeated live-hints test failure has the same underlying cause | 1 |
| read-by | [agent:1hb--code][2] | Need whether the auto-refresh warmup NEW failure matches this flake | 1 |
| read-by | [agent:1iu--code][3] | Need whether this bead owns the warmup GC flake | 1 |
| read-by | [agent:1k3--code][4] | Check whether the existing GC warmup flake report matches this check failure | 1 |
| read-by | [agent:1m5--code][5] | Check whether it owns the test_refresh_warmup_gc flake hit by my sase tool run check | 1 |
| read-by | [agent:1mo--code][6] | Scoped check hit this exact flake; confirm the signature matches before corroborating | 2 |
| read-by | [agent:1n3--code][7] | Check whether this bead owns the refresh_warmup_gc test failure seen in my check run | 1 |
| read-by | [agent:sase-1vb.3][8] | Check whether the stopped refresh warmup test is already tracked | 1 |
| read-by | [agent:sase-1vb.4][9] | check warmup GC flake ownership for sase-1vb.4 | 1 |
| read-by | [agent:sase-1vb.land][10] | Owner of warmup GC flake; check scope and notes for follow-up corroboration | 1 |
| read-by | [agent:sase-1vd.land][11] | Need the candidate report to judge duplicates of sase-1vd follow-ups | 1 |
| read-by | [agent:sase-1vn.4.1.land][12] | Judge whether the countdown-tick GC flake shares sase-1v2's root cause | 3 |
| read-by | [agent:sase-1wd.4][13] | Triage named this bead as possible owner of the warmup GC test failure | 1 |
| read-by | [agent:sase-1we.2--1][14] | Need to determine whether this existing task tracks the scoped test failure before recording phase follow-up | 1 |
| read-by | [agent:sase-1x4.11.5][15] | Need whether sase-1v2 already tracks the Agents-tab warmup GC leak this check attributed | 1 |
| read-by | [agent:sase-1xa.3][16] | Check whether this bead tracks the flake that failed my check | 1 |
| read-by | [agent:sase-1xx.3][17] | Triage names it as possible owner of a check failure | 1 |
| read-by | [agent:sase-1xx.5][18] | Confirm this bead tracks the one KNOWN check failure | 1 |
| read-by | [agent:toobig-ao.agent_session_members.0][19] | Need candidate scope before corroborating the exact refresh garbage-collection failure. | 1 |
| read-by | [agent:toobig-au.test_staged_inactive_host.0][20] | Need whether the NEW check failure's possible owner already tracks this warmup GC flake | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1fj.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1hb.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1iu.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1k3.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1m5.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1mo.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1n3.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vb.3/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vb.4/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vb.land/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vd.land/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vn.4.1.land/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wd.4/README.md
[14]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1we.2.md
[15]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.11.5/README.md
[16]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.3/README.md
[17]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.3/README.md
[18]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.5/README.md
[19]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-ao.agent_session_members.0/README.md
[20]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-au.test_staged_inactive_host.0/README.md

<!-- sase:referenced-by:end -->
