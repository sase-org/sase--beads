# Bead: sase-1oh — Task-bead backlog, epic 1: fix the five most important open task beads

[Bead Pages](../README.md) / sase-1oh

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.14m](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.14m.md) · **Assignee:** `sase-1oh.land`
**Created:** 2026-10-26 14:14:58 EDT · **Closed:** 2026-10-27 07:46:20 EDT
**Plan:** [202610/backlog\_epic\_top\_five\_task\_beads.md](https://github.com/sase-org/sase--plans/blob/main/202610/backlog_epic_top_five_task_beads.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/backlog_epic_top_five_task_beads.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/backlog_epic_top_five_task_beads.md

<!-- sase:links:end -->

## Description

The five most important open task beads in the sase project are resolved on master and closed with recorded evidence: sase-1of (Full CI visual-test red), sase-14r (the shard-timings table is about to turn Master Gate red), sase-1nw (the stuck bead read model burns CPU and disk on athena), sase-yo (closed-as-done beads strand unlanded work), and sase-1dp (agent transcripts reach the public sidecar unscanned). The land agent then starts the next backlog epic, five beads at a time, until no workable task bead remains.

## Notes

[2026-10-27T11:46:20Z · sase-1oh.land] LANDED (sase-1oh.land) at sase master c687d8b6eb, sase-core pin 800caef4. Decisions honored: secret_scan = build; dormant_flakes = close (carried to the next-epic step).

VERIFY (step 1). All five phases are closed; I read every child note, both child epics (sase-1oh.4.1, sase-1oh.5.1) and their landing notes, and the epic's commits 7c9bfa89f7, dd12f981ae, f4591e9106, 67edb9677d, eb365afe30, 13abbfb01e, 0f76e05de4, 3f0044196d, cecfbbab2f and c687d8b6eb, plus core 7b88b98d, 4f17b727, 416db289 and 800caef4. Owned task beads:
- sase-1of: closed done by sase-1oh.1. Full CI visual-test is green on the golden-refresh SHA dd12f981ae (run 40400940314) and on later runs 40432890903 and 40470130984.
- sase-14r: closed done. 45 shard tests passed; drift is 6.9% (5627 files vs 5263 measured).
- sase-1nw: closed done. Core bead::read_model 38/38 passed at the pin. Live cache meta is unstuck (crate_version 0.42.7, current frontier) after the reinstall gate custom-7063d7d4. The residual churn comes from mixed-version stale processes; see FOLLOW-UPS.
- sase-yo: closed done. 81 + 4 Python recovery/stranded tests passed; core completion_recovery 5 and landing 7 passed.
- sase-1dp: closed done. 94 protection/GH013 tests passed on the integrated tip. Push protection is on for sase--agents (gate custom-85522f5d).

Final verification: `sase tool run check` 3c9993187567944b58693eb55732f974 succeeded.

INTEGRATE (step 2). I reviewed every non-epic commit since 7c9bfa89f7. Agents-sync splits 918b019dfc, 0430b06fd7 and 887175c3e5 rewrote modules this epic touched; the sase-1oh.5.1 closeout c687d8b6eb was rebased onto them and the integrated tip passes. aa97e544b0 (--retry-key) shares the protected drain. Wait-check stranded alerts (fabfff06e0, c74a32c5c4) and the single-turn lookup 98cb07ebb8 consume the recovered-open stranded surfaces. The sase-1oe pin ratchets include 7b88b98d and 651d1933. Capacity work (sase-1om/sase-1oj) does not overlap. No duplicate or conflicting code needed changes.

FOLLOW-UPS:
- sase-1oh.3 #1 (reinstall gate): satisfied by custom-7063d7d4 (`sase update`). Stale long-lived processes still hold the old extension (about 1.7 GB/min of read-model thrash), so as my final action I raise a gate to restart them and verify, and its follow-up records the result on sase-1nw.
- Mixed-version read-model thrash: DISCOVERED ISSUE on active epic sase-1oj.
- sase-1oh.4 follow-ups sase-1on, sase-1oo and sase-1oj, and sase-1oh.5.1's sase-1or, sase-1os and the sase-1ny +1: already routed by the child landers; preserved, not refiled.
- sase-1oh.5 #5/#6, the owner-approved credential rotation and history purge: new task sase-1ot (large, ready).
- Push protection for the beads/plans/research sidecars: declined. The owner limited enforcement to sase--agents in gate custom-85522f5d, and no scanner evidence exists for those sidecars.
- Full CI red on non-epic nodes: DISCOVERED ISSUE notes on sase-1om (`sase agent load` completion-spec drift; a hard-coded athena hostname in test_agent_load_cli), sase-1nv.5.1 (Python 3.12 argparse help in test_sync_help) and sase-1oj (fake-PID lineage fixture).

epic-symbols: none for sase-1oh or any descendant.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1oh.1](sase-1oh.1.md) | Green Full CI's visual-test after the Statistics language breakdown (sase-1of) | ✓ closed | small | 2026-10-26 | 1 | 1 |
| [sase-1oh.2](sase-1oh.2.md) | Refresh the shard-timings table and make the ratchet catch drift (sase-14r) | ✓ closed | medium | 2026-10-26 | 1 | 1 |
| [sase-1oh.3](sase-1oh.3.md) | Make a crate-version mismatch converge in the bead read model (sase-1nw) | ✓ closed | large | 2026-10-26 | 1 | 1 |
| [sase-1oh.4](sase-1oh.4.md) | Never leave a bead closed as done when its turn's commit never lands (sase-yo) | ✓ closed | large | 2026-10-26 | 0 | 0 |
| [sase-1oh.5](sase-1oh.5.md) | Scan agents-sidecar transcripts before publication and survive GH013 (sase-1dp) | ✓ closed | large | 2026-10-26 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1oh: Task-bead backlog, epic 1: fix the five most important open task beads [closed]"]
    n1["sase-1oh.1: Green Full CI's visual-test after the Statistics language breakdown (sase-1of) [closed]"]
    n2["sase-1oh.2: Refresh the shard-timings table and make the ratchet catch drift (sase-14r) [closed]"]
    n3["sase-1oh.3: Make a crate-version mismatch converge in the bead read model (sase-1nw) [closed]"]
    n4["sase-1oh.4: Never leave a bead closed as done when its turn's commit never lands (sase-yo) [closed]"]
    n5["sase-1oh.4.1: Reopen beads whose completed work fails host finalization [closed]"]
    n6["sase-1oh.4.1.1: Add atomic Rust recovery of closes owned by a failed run [closed]"]
    n7["sase-1oh.4.1.2: Connect terminal finalizer failures to durable bead recovery [closed]"]
    n8["sase-1oh.4.1.3: Verify reopened work blocks progress and appears in stranded surfaces [closed]"]
    n9["sase-1oh.5: Scan agents-sidecar transcripts before publication and survive GH013 (sase-1dp) [closed]"]
    n10["sase-1oh.5.1: Protect agents-sidecar publication from secrets and recover from GH013 [closed]"]
    n11["sase-1oh.5.1.1: Define core publication protection and durable blocked-content state [closed]"]
    n12["sase-1oh.5.1.2: Withhold unsafe run files without breaking snapshots or clean runs [closed]"]
    n13["sase-1oh.5.1.3: Protect prompt documents, captured objects, and deferred restoration [closed]"]
    n14["sase-1oh.5.1.4: Recover all publisher paths from GH013 without replaying blocked bytes [closed]"]
    n15["sase-1oh.5.1.5: Audit published content privately and prepare reviewed rollout actions [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n4 --> n5
    n5 --> n6
    n5 --> n7
    n5 --> n8
    n0 --> n9
    n9 --> n10
    n10 --> n11
    n10 --> n12
    n10 --> n13
    n10 --> n14
    n10 --> n15
    n6 -.-> n7
    n6 -.-> n8
    n7 -.-> n8
    n11 -.-> n12
    n11 -.-> n13
    n12 -.-> n13
    n12 -.-> n14
    n13 -.-> n14
    n14 -.-> n15
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1oh.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oh.1/README.md) | [sase-1oh.1](sase-1oh.1.md) | 1 |
| [bbugyi200.athena.sase-1oh.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oh.2/README.md) | [sase-1oh.2](sase-1oh.2.md) | 1 |
| [bbugyi200.athena.sase-1oh.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1oh.3.md) | [sase-1oh.3](sase-1oh.3.md) | 1 |
| [bbugyi200.athena.sase-1oh.4.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oh.4.1.1/README.md) | [sase-1oh.4.1.1](sase-1oh.4.1.1.md) | 1 |
| [bbugyi200.athena.sase-1oh.4.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oh.4.1.2/README.md) | [sase-1oh.4.1.2](sase-1oh.4.1.2.md) | 1 |
| [bbugyi200.athena.sase-1oh.4.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oh.4.1.3/README.md) | [sase-1oh.4.1.3](sase-1oh.4.1.3.md) | 1 |
| [bbugyi200.athena.sase-1oh.4.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1oh.4.1.land.md) | [sase-1oh.4.1](sase-1oh.4.1.md) | 3 |
| [bbugyi200.athena.sase-1oh.5.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oh.5.1.1/README.md) | [sase-1oh.5.1.1](sase-1oh.5.1.1.md) | 2 |
| [bbugyi200.athena.sase-1oh.5.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oh.5.1.2/README.md) | [sase-1oh.5.1.2](sase-1oh.5.1.2.md) | 1 |
| [bbugyi200.athena.sase-1oh.5.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oh.5.1.3/README.md) | [sase-1oh.5.1.3](sase-1oh.5.1.3.md) | 1 |
| [bbugyi200.athena.sase-1oh.5.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1oh.5.1.4.md) | [sase-1oh.5.1.4](sase-1oh.5.1.4.md) | 1 |
| [bbugyi200.athena.sase-1oh.5.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1oh.5.1.land.md) | [sase-1oh.5.1](sase-1oh.5.1.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7c9bfa8`](https://github.com/sase-org/sase/commit/7c9bfa89f78f79df699327904d578dea02034e4f) | fix(ci): catch shard timing drift before gate breaks | [sase-1oh.2](sase-1oh.2.md) | 2026-10-26 15:11:20 EDT |
| sase-core | [`sase-core@4f17b72`](https://github.com/sase-org/sase-core/commit/4f17b727bdbff69515a5cebc5db099ca549edf98) | feat(beads): recover failed-run closes atomically | [sase-1oh.4.1.1](sase-1oh.4.1.1.md) | 2026-10-26 15:40:41 EDT |
| sase | [`dd12f98`](https://github.com/sase-org/sase/commit/dd12f981ae3256d135114dc46aaa2eb4ecb73ddf) | test(ace): refresh statistics language snapshots | [sase-1oh.1](sase-1oh.1.md) | 2026-10-26 15:41:28 EDT |
| sase-core | [`sase-core@7b88b98`](https://github.com/sase-org/sase-core/commit/7b88b98d40162590c4226192fa27993f08d024a5) | fix(bead-read-model): converge crate-version mismatch recovery | [sase-1oh.3](sase-1oh.3.md) | 2026-10-26 16:14:28 EDT |
| sase-core | [`sase-core@416db28`](https://github.com/sase-org/sase-core/commit/416db28904d080f5fc1ed884dfc256a4d0427fa6) | feat(core): add publication protection policy | [sase-1oh.5.1.1](sase-1oh.5.1.1.md) | 2026-10-26 17:06:52 EDT |
| sase | [`f4591e9`](https://github.com/sase-org/sase/commit/f4591e9106830fb5e558d71f506b4a2d9fe9791b) | feat(agents-sync): add publication protection state | [sase-1oh.5.1.1](sase-1oh.5.1.1.md) | 2026-10-26 17:10:06 EDT |
| sase | [`67edb96`](https://github.com/sase-org/sase/commit/67edb9677d23a2cdc93b71d944c551336f6416e3) | feat(agents-sync): withhold unsafe transcript bytes without breaking clean publication | [sase-1oh.5.1.2](sase-1oh.5.1.2.md) | 2026-10-26 20:17:10 EDT |
| sase | [`eb365af`](https://github.com/sase-org/sase/commit/eb365afe30ba8a1b8c5c291f6e0e1be26c999a12) | fix(finalizers): resolve symvision items for failed-close recovery | [sase-1oh.4.1.2](sase-1oh.4.1.2.md) | 2026-10-26 20:18:19 EDT |
| sase | [`13abbfb`](https://github.com/sase-org/sase/commit/13abbfb01ed4df28e9330ce07b70c2c3d03ecae0) | feat(beads): surface recovered open work as stranded | [sase-1oh.4.1.3](sase-1oh.4.1.3.md) | 2026-10-26 22:59:23 EDT |
| sase | [`0f76e05`](https://github.com/sase-org/sase/commit/0f76e05de4dfcef4655a2eae0f9ca74e44f68211) | feat(agents-sync): withhold unsafe prompt-archive text without breaking clean publication | [sase-1oh.5.1.3](sase-1oh.5.1.3.md) | 2026-10-27 00:54:32 EDT |
| sase-core | [`sase-core@800caef`](https://github.com/sase-org/sase-core/commit/800caef4c70039ccf299a0ecca379142f80234c2) | fix(beads): recover every eligible failed-run close in one mutation | [sase-1oh.4.1](sase-1oh.4.1.md) | 2026-10-27 01:14:00 EDT |
| sase | [`3f00441`](https://github.com/sase-org/sase/commit/3f0044196d5e385912b09efbd5477d6c58cee2c7) | fix(finalizers): require current landing proof and retry recovery commits | [sase-1oh.4.1](sase-1oh.4.1.md) | 2026-10-27 02:21:17 EDT |
| sase--plans | [`sase--plans@d940a57`](https://github.com/sase-org/sase--plans/commit/d940a57a9479d74d4d956bcb429a94ee2970b733) | docs(plans): mark failed-close recovery plans done after landing | [sase-1oh.4.1](sase-1oh.4.1.md) | 2026-10-27 02:27:41 EDT |
| sase | [`cecfbba`](https://github.com/sase-org/sase/commit/cecfbbab2f40f9457f6565cd8d0a55bb358ffce8) | feat(agents-sync): recover all publisher paths from GH013 without replaying blocked bytes | [sase-1oh.5.1.4](sase-1oh.5.1.4.md) | 2026-10-27 02:44:27 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.cld][1] | research: earlier chain epic 1 decisions and outcome | 1 |
| read-by | [agent:research.30.grk][2] | Need the precursor backlog epic that the numbered chain inherited from | 1 |
| read-by | [agent:research.30.mus][3] | researching 5-batch task bead cleanup epic chain | 1 |
| read-by | [agent:sase-1oh.4.1.1][4] | Need source task and parent-plan context for the recovery phase | 1 |
| read-by | [agent:sase-1wv.land][5] | Check whether the epic that introduced the code behind a sase-1wv follow-up is still active | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.mus/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oh.4.1.1/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wv.land/README.md

<!-- sase:referenced-by:end -->
