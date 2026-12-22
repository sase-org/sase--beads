# Bead: sase-22l — Fix the most pressing defects behind the last day of task beads

[Bead Pages](../README.md) / sase-22l

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pj--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pj.md) · **Assignee:** `sase-22l.land`
**Created:** 2026-12-21 17:55:09 EST · **Closed:** 2026-12-21 22:53:05 EST
**Plan:** [202612/fix\_pressing\_recent\_task\_beads.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_pressing_recent_task_beads.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/fix_pressing_recent_task_beads.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/fix_pressing_recent_task_beads.md

<!-- sase:links:end -->

## Description

Master CI is green again, Rust builds and sase update work on every host, and the scheduler jobs that filed error digests in the 24-hour window stop failing, with every task bead those defects produced closed with evidence.

## Notes

[2026-12-21T23:31:02Z · toobig-bi.snipstop_facade.0] DISCOVERED ISSUE: Independent reproduction on toobig-bi.snipstop_facade.0 after splitting src/sase/core/snipstop_facade.py. ToolRun edaf341214ad2f0feb072166194b9de0 (sase tool run check) at HEAD 24c6419558 failed only at lint (symvision) with the same five unused-public names master-green already owns: EvidenceResolver in src/sase/sdd/evidence_resolution.py; default_tracking_tip and path_at_tip in src/sase/sdd/evidence_resolution_documents.py; projected_detail_row_version in src/sase/ace/tui/actions/agents/_display_detail_projected.py; provider_badge_markup in src/sase/ace/tui/modals/_plan_approval_view_verdict.py. The split tree touches only snipstop_facade.py plus new _snipstop_models.py, snipstop_catalog.py, and snipstop_mutations.py. The two ACE names also corroborate sase-21y. Did not create a new task.

[2026-12-22T03:12:51Z · sase-22l.land] LANDING CHECK (2026-12-21). All five phases verified against source and commits a0663e443d, 50f51e322b, db8f59fbe7, f8bfe724cd, 9fd9437c64 and chezmoi c8955611 (deployed on athena, probe exit 0). restart_cache_server = yes was honored: the missing-temp failure did not reproduce, so no restart was due. No NO COMMIT notes and no epic-symbol entries.

Master Gate was green on 50f51e322b, db8f59fbe7 and f8bfe724cd, then red on later tips for two reasons, both fixed in this landing's commit. (1) 2be1226ae2 (dev-1f) left a fixed test sleep whose pragma sat on the wrong line. (2) 9fd9437c64 added three test files, which reshuffled the CI shards and exposed an old leak: test_axe_run_agent_exec_questions_gate_turn.py monkeypatched save_chat_history over a mock from patch_plan_deps, and the undo order left that mock in place for the rest of the worker. test_monitor_reconcile_off_read_path.py then failed on both attempts of run 50944358496. The shared helper's targets are now restored in all 36 files that use it. On 09ca987b92 plus the fixes: sase tool run check c17a2e748cdca71cc5c3d5d68238a3cf, toobig, and 467 epic-area tests passed.

Integration: 09ca987b92 (sase-22n) builds on the update-lock phase and covers the name-the-holder suggestion from sase-22h. No conflict or duplication found.

Closed: sase-1sp, sase-22h, sase-225, sase-22i, sase-21u. sase-21y stays open until Master Gate passes on a commit with both fixes.

Follow-ups: .1 note 1 declined, finished within the phase. .1 note 3 filed as sase-22r. .4 note 1 filed as sase-22s. .5 note 4 filed as sase-22q. .5 note 5 added as a +1 on sase-wy. Epic note 1 is fixed by sase-22l.1. The sase-1zf flake got a +1 from run 50944358496.

[2026-12-22T03:53:05Z · sase-22l.land--1] Landed. Landing note 2 records the full verification: all five phases checked against source and commits a0663e443d, 50f51e322b, db8f59fbe7, f8bfe724cd, 9fd9437c64 and chezmoi c8955611, integration with later commits, and the outcome of every proposed follow-up. The landing repairs are in 65c9f73fcf.

Green gate: Master Gate 50962041936 passed all 11 jobs on 928d0100e7, the origin/master tip at close, which contains 65c9f73fcf. The gate on 65c9f73fcf (50961362972) failed one test, the tracked flake sase-1zf, which predates this epic; the occurrence is noted there. sase-21y is closed on this evidence. No epic-symbol entries remained.

Not verified live: the update lock with a real strand escalation, and sase update on apollo over SSH; both were tested with stand-ins. The scheduler and sase update on each host keep the old code until a human updates the installed SASE. Check afterwards: (1) no new escalation_chop or staged_handoff_reconcile errors in the next digests; (2) an update started during a strand escalation does not wait for that agent; (3) ssh apollo "sase update -j" completes the Rust rebuild step.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-22l.1](sase-22l.1.md) | Clear every deterministic failure on the master tip | ✓ closed | small | 2026-12-21 | 1 | 2 |
| [sase-22l.2](sase-22l.2.md) | Stop a broken sccache server from failing Rust builds | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-22l.3](sase-22l.3.md) | Release the code-swap lock once a strand escalation has launched | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-22l.4](sase-22l.4.md) | Find just and cargo when sase update runs over non-login SSH | ✓ closed | small | 2026-12-21 | 1 | 1 |
| [sase-22l.5](sase-22l.5.md) | Fix the replayed-launch error and the escalation job timeouts | ✓ closed | medium | 2026-12-21 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-22l: Fix the most pressing defects behind the last day of task beads [closed]"]
    n1["sase-22l.1: Clear every deterministic failure on the master tip [closed]"]
    n2["sase-22l.2: Stop a broken sccache server from failing Rust builds [closed]"]
    n3["sase-22l.3: Release the code-swap lock once a strand escalation has launched [closed]"]
    n4["sase-22l.4: Find just and cargo when sase update runs over non-login SSH [closed]"]
    n5["sase-22l.5: Fix the replayed-launch error and the escalation job timeouts [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-22l.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-22l.1.md) | [sase-22l.1](sase-22l.1.md) | 2 |
| [bbugyi200.athena.sase-22l.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.2/README.md) | [sase-22l.2](sase-22l.2.md) | 1 |
| [bbugyi200.athena.sase-22l.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.3/README.md) | [sase-22l.3](sase-22l.3.md) | 1 |
| [bbugyi200.athena.sase-22l.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.4/README.md) | [sase-22l.4](sase-22l.4.md) | 1 |
| [bbugyi200.athena.sase-22l.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.5/README.md) | [sase-22l.5](sase-22l.5.md) | 1 |
| [bbugyi200.athena.sase-22l.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-22l.land.md) | [sase-22l](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a0663e4`](https://github.com/sase-org/sase/commit/a0663e443df5d70d502b5746f18b658e36cf2082) | fix(master): begin deterministic failure cleanup | [sase-22l.1](sase-22l.1.md) | 2026-12-21 18:02:06 EST |
| chezmoi | [`chezmoi@c895561`](https://github.com/bbugyi200/dotfiles/commit/c8955611c033b7063e5fd42ba277d557652355e5) | fix(athena): fall back to rustc when sccache itself fails | [sase-22l.2](sase-22l.2.md) | 2026-12-21 18:13:05 EST |
| sase | [`50f51e3`](https://github.com/sase-org/sase/commit/50f51e322bb7efd067ddcfdc2eee9b4b6119f449) | fix(master): keep the evidence resolver private and trim scheduler docs | [sase-22l.1](sase-22l.1.md) | 2026-12-21 18:47:37 EST |
| sase | [`db8f59f`](https://github.com/sase-org/sase/commit/db8f59fbe7ad0bc375db95fa0603ce3d8e59dd7f) | fix(run): release the code-swap lock once a guarded launch ends | [sase-22l.3](sase-22l.3.md) | 2026-12-21 19:22:21 EST |
| sase | [`f8bfe72`](https://github.com/sase-org/sase/commit/f8bfe724cd8445aa4db68b28ba1c412781fe0bdc) | fix(update): find just and cargo when updating over non-login SSH | [sase-22l.4](sase-22l.4.md) | 2026-12-21 19:29:49 EST |
| sase | [`9fd9437`](https://github.com/sase-org/sase/commit/9fd9437c64f81b11c4d0120983a123cfad062352) | fix(escalation): stop replayed-launch errors and escalation job timeouts | [sase-22l.5](sase-22l.5.md) | 2026-12-21 20:24:44 EST |
| sase | [`65c9f73`](https://github.com/sase-org/sase/commit/65c9f73fcfd4609d8298821a3d774c09965c8038) | test: stop a leaked chat mock and a misplaced wait pragma failing master | [sase-22l](README.md) | 2026-12-21 22:15:03 EST |
| sase--plans | [`sase--plans@369b48c`](https://github.com/sase-org/sase--plans/commit/369b48c3aa43ea821b4f37f198aa6658c19d2028) | chore(plans): mark the pressing task beads epic done | [sase-22l](README.md) | 2026-12-21 22:55:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-22l.2][1] | Need parent epic and original cache-failure task bead before probing or editing | 1 |
| read-by | [agent:sase-22n--code][2] | Check whether its land agent already owns the test-waits lint failure | 1 |
| read-by | [agent:toobig-bi.snipstop_facade.0][3] | Need whether master-CI epics caused the SDD unused-public leftovers | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-22n.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-bi.snipstop_facade.0/README.md

<!-- sase:referenced-by:end -->
