# Bead: sase-20w — Keep Bob launch status accurate while a SASE worker starts

[Bead Pages](../README.md) / sase-20w

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ok](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ok.md) · **Assignee:** `sase-20w.land`
**Created:** 2026-12-19 08:42:24 EST · **Closed:** 2026-12-19 13:25:40 EST
**Plan:** [202612/bob\_launch\_status.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_launch_status.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_launch_status.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_launch_status.md

<!-- sase:links:end -->

## Description

One approved request starts one worker, shows Queued during startup and Running once verified, and alerts only when launch remains uncertain.

## Notes

[2026-12-19T17:54:19Z · sase-20w.land] Land verification (Steps 1-3):
- Phase core (sase-20w.1, sase-core@2ac03224, verified on HEAD 76866ad8): verified_owner_is_live wired into host_completion_verdict_with_probes (live project ace-run and post-gate successors without running.json classify Running; stale/stopped/dead/zombie/mismatched/unverifiable/workflow-only stay unknown; waiting/gate/incomplete-history/terminal precedence preserved); evaluate_admission settles matching outstanding reservations on in_progress beads or with live worker proof as retire/launch_proven without inferring closure, proc ack, or foreign identity. Re-verified on sase-core@76866ad8: host_completion 46/46, approved_launch 8/8, host_liveness 14/14, sase_core_py approved_launch 3/3 + host_completion 2/2, cargo fmt --check clean.
- Phase host (sase-20w.2, sase@23e1983f94, verified on HEAD 8d1bda49e1): sase-core-revision.txt pinned at 76866ad8 (descendant of 2ac03224, 2e0a4fa2, 98356c9e) with release pins unchanged; _bead_task_triage_admission.py no longer infers done_marker_exists from bare Status.CLOSED/IN_PROGRESS and marks launch_proven reservations launched before retiring; read-only launch_proc_status and is_task_launch_proc return only status without leaking task/command/path data; docs/reference/work-units/bead-approved-launch.md updated. Re-verified on sase@8d1bda49e1 + Justfile cleanup: 109/109 passed across test_axe_chop_bead_task_triage_admission.py, test_approved_launch_api.py, test_task_launch.py, test_host_completion.py, and test_host_completion_gates.py; ruff, mypy (6972 files), toobig, keep-sorted, docs-lint, fmt-py/md/docs-check all clean.
- Phase bridge (sase-20w.3, sase-bob@81d382c + 6b452e7, sase@ea0dfb157f): SaseAdmission/FakeAdmission expose launch_proc_status; harvest.py keeps matching active startup procs Queued with 60s durable reserve-to-ack grace and 1800s stale-proc fallback, rechecks proof before alerting, repairs stale held/launch-unproven notes on proven rows, ages Running without false heartbeats or terminal unknown, and updates docs/dispatch.md. Re-verified on sase-bob@6b452e7 against built sase + sase-core@76866ad8: test_grant_harvest.py 44/44 (including all real-binding incident/reopen/race/stale-note replays), test_sase_api.py 47/47 (1 deselected sase-20v.1.5), test_harvest.py 120/120 (1 deselected sase-20u), ruff check/format clean.
- Post-epic integration: audited intervening commits in sase-core (2e0a4fa2, 98356c9e/sase-21g.1, 76866ad8), sase (08978cd447, a7a1a9926b, 8d1bda49e1/sase-21g.2), and sase-bob (c315f98/sase-20v.1.5). No conflicts or duplications; sase-21g.1/.2 preserved verified_owner_is_live and host_completion tests cleanly. Zero NO COMMIT notes; all cited decisions honored.
- Follow-up triage (/sase_new_task): sase-20w.2 note #1 (18 GIT_EDITOR=false rebase failures) -> +1 on sase-200 (+7); sase-20w.3 note #1 (7 sase-bob research-mode unit tests without sase-research-artifacts) -> +1 on sase-20u (+1); sase-20w.3 note #2 (sase-bob test_a_draft_with_attachments_creates_one_note_with_manifest newline failure + store.py 63% branch coverage from c315f98/sase-20v.1.5) -> DISCOVERED ISSUE note recorded on active epic sase-20v.1 (no standalone task created).
- Epic symbols & closeout: removed --epic-symbol 'sase-20w(launch_proc_status)' from Justfile; check_epic_symbol_freshness and symvision (with SYMVISION_EXTERNAL_REPO_PATHS=.../sase-bob) pass cleanly with the URI pragma on launch_proc_status standing alone. Marked plan:202612/bob_launch_status.md status: done. Staging prepared host-completion verification monitor (just check, accept: no-new) to commit sase (with bead_action: close so origin/master:Justfile drops the row before sase-20w closes) and plans. sase-20w has no parent_bead.

[2026-12-19T18:25:40Z · sase-20w.land--1] Closed by explicit `sase stitch create -B close` after create_commit landed 58138de7af ("chore(symvision): retire sase-20w launch_proc_status epic symbol"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-20w` if more work remains.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-20w.1](sase-20w.1.md) | Recognize live project workers and retain proof when retiring a grant | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [sase-20w.2](sase-20w.2.md) | Pin the core fixes and expose the active task launch to Bob | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [sase-20w.3](sase-20w.3.md) | Keep startup queued and reconcile stale Bob notes | ✓ closed | medium | 2026-12-19 | 1 | 3 |

## Lineage

```mermaid
flowchart TD
    n0["sase-20w: Keep Bob launch status accurate while a SASE worker starts [closed]"]
    n1["sase-20w.1: Recognize live project workers and retain proof when retiring a grant [closed]"]
    n2["sase-20w.2: Pin the core fixes and expose the active task launch to Bob [closed]"]
    n3["sase-20w.3: Keep startup queued and reconcile stale Bob notes [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-20w.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.1/README.md) | [sase-20w.1](sase-20w.1.md) | 1 |
| [bbugyi200.athena.sase-20w.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.2/README.md) | [sase-20w.2](sase-20w.2.md) | 1 |
| [bbugyi200.athena.sase-20w.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20w.3.md) | [sase-20w.3](sase-20w.3.md) | 3 |
| [bbugyi200.athena.sase-20w.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20w.land.md) | [sase-20w](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@2ac0322`](https://github.com/sase-org/sase-core/commit/2ac03224a280b24faae9147e308ba78b8a2cfde0) | fix(core): recognize live project workers and prove in-progress reservations | [sase-20w.1](sase-20w.1.md) | 2026-12-19 09:34:32 EST |
| sase | [`23e1983`](https://github.com/sase-org/sase/commit/23e1983f94240011f9f7c2a6012900ecd3a76cff) | feat(bead): ratchet sase-core, refine launch proofs, and add launch\_proc\_status | [sase-20w.2](sase-20w.2.md) | 2026-12-19 11:07:32 EST |
| sase | [`ea0dfb1`](https://github.com/sase-org/sase/commit/ea0dfb157f0c683f13da0273efc7f53ac60ef0d2) | feat(bob-launch): keep startup Queued via host proc status and repair stale notes | [sase-20w.3](sase-20w.3.md) | 2026-12-19 11:38:54 EST |
| sase-bob | [`sase-bob@81d382c`](https://github.com/bobs-org/sase-bob/commit/81d382c4fb210fb81bea5c696c1810b61aba9ed6) | feat(bob-launch): keep startup Queued via host proc status and repair stale notes | [sase-20w.3](sase-20w.3.md) | 2026-12-19 11:42:02 EST |
| sase-bob | [`sase-bob@6b452e7`](https://github.com/bobs-org/sase-bob/commit/6b452e7be68a9a40cc14a7b278cdd3b46a5d4210) | fix(bob-launch): harden startup reconciliation and add real-binding replay tests | [sase-20w.3](sase-20w.3.md) | 2026-12-19 12:21:12 EST |
| sase | [`58138de`](https://github.com/sase-org/sase/commit/58138de7af46c9d1713d855caab3ef420296f528) | chore(symvision): retire sase-20w launch\_proc\_status epic symbol | [sase-20w](README.md) | 2026-12-19 13:25:08 EST |
| sase--plans | [`sase--plans@90eb71b`](https://github.com/sase-org/sase--plans/commit/90eb71b4ed0929dc7ffb8432fbaecca4c4fa6294) | chore(plans): mark bob\_launch\_status plan done (sase-20w) | [sase-20w](README.md) | 2026-12-19 13:25:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1op][1] | Distinguish the Bob startup status work from timing causes in the sase-21h case | 1 |
| read-by | [agent:sase-1yx.land][2] | Confirm status of active launch-status follow-up epic sase-20w before finalizing closing report | 3 |
| read-by | [agent:sase-20w.1][3] | Need parent epic JSON including DECISIONS and design file | 2 |
| read-by | [agent:sase-20w.2][4] | Need parent epic scope, decisions, and notes | 1 |
| read-by | [agent:sase-20w.3][5] | Need parent epic decisions for phase work | 2 |
| read-by | [agent:sase-20w.3--esc_7821f207][5] | Check parent epic status, decisions, and child phases | 1 |
| read-by | [agent:sase-21g.1][6] | reconcile sase-20w phases | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1op/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.1/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.2/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20w.3.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.1/README.md

<!-- sase:referenced-by:end -->
