# Bead: sase-20w.3 — Keep startup queued and reconcile stale Bob notes

[Bead Pages](../README.md) / [sase-20w](README.md) / sase-20w.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ok](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ok.md) · **Assignee:** `sase-20w.3` · **Size:** medium
**Created:** 2026-12-19 08:42:25 EST · **Closed:** 2026-12-19 12:19:53 EST
**Plan:** [202612/bob\_launch\_status.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_launch_status.md)

## Description

bridge: use the host facts in sase-bob, preserve real uncertainty alerts, and replay the incident through harvest and the host APIs.

## Notes

[2026-12-19T16:29:01Z · sase-20w.3] PROPOSED FOLLOW-UP: Seven sase-bob research-mode unit tests (including test_research_harvest_grant_proof_and_declined_via_tick) fail on clean origin/main without sase-research-artifacts — already tracked by sase-20u (7 KNOWN in sase tool run check).

[2026-12-19T16:36:36Z · sase-20w.3] PROPOSED FOLLOW-UP: sase-bob tests/test_sase_api.py::test_a_draft_with_attachments_creates_one_note_with_manifest (added by sase-20v.1.5 commit c315f98 on clean origin/main) fails against current sase-core because created.initial_note strips trailing newline ("...image-1.png" != "...image-1.png\n"); also src/bob_sase/store.py from c315f98 is at 63% branch coverage. Note for sase-20w.land: drop the re-keyed --epic-symbol "sase-20w(launch_proc_status)" row in sase/Justfile at landing (the URI pragma in src/sase/bead/approved_launch.py now stands alone against sase-bob origin/main).

[2026-12-19T17:19:53Z · sase-20w.3--esc_7821f207] Completed and verified phase bridge (sase-20w.3) against source sase (ea0dfb157f) and sase-core (98356c9e, descendant of 2ac03224 and pin 2e0a4fa2; sase_core_rs 0.46.12). Fixed mypy strict error in sase-bob/src/bob_sase/sase_api.py (_normalize_proc_status); refined src/bob_sase/harvest.py so unavailable proc status and invalid/non-positive/future timestamps take the safe hold path immediately, _rechecked_proof re-reads reservation/bead/agent and feeds fresh host facts into _map_note in the same pass, proven rows progress past legacy released/unavailable reservations without spurious queued writes, stale held/launch unproven notes repair to running/needs_you or clear to queued without claiming liveness when pending, and running notes age into Checking without renewing observed_at or writing unknown. Added real-binding approved-plan replay tests (95s startup, reopen between submission/proof and proof/note-write, lost ack + reopen + single alert + late proof, exit-0 hold vs recheck-between-reads win, pending plan gate -> running coder, child epic live phase, unavailable/invalid timestamps, stale-note repair, and real proc store contract). Verified in sase-bob: ruff check/format clean, mypy --strict 0 issues (40 files), test_grant_harvest.py 44/44 passed (including test_core_evaluator_holds_a_blocked_waiting_grant), sase tool run check (39b9ceae2e078b4c7d82270dc56fba33) 90.17% coverage (>=90% gate), 1143 passed / 73 skipped / 8 clean-base failures (7 KNOWN tracked by sase-20u; 1 clean-base failure test_a_draft_with_attachments_creates_one_note_with_manifest from c315f98/sase-20v.1.5 recorded as PROPOSED FOLLOW-UP). Verified in sase: no --epic-symbol entries for sase-20w.3, just _lint-symvision clean against linked sase-bob, 97/97 host approved_launch/host_completion/triage/task_launch tests passed.

## Dependencies

- **Depends on:** [sase-20w.2](sase-20w.2.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-20w.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20w.3.md) | [sase-20w.3](sase-20w.3.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ea0dfb1`](https://github.com/sase-org/sase/commit/ea0dfb157f0c683f13da0273efc7f53ac60ef0d2) | feat(bob-launch): keep startup Queued via host proc status and repair stale notes | [sase-20w.3](sase-20w.3.md) | 2026-12-19 11:38:54 EST |
| sase-bob | [`sase-bob@81d382c`](https://github.com/bobs-org/sase-bob/commit/81d382c4fb210fb81bea5c696c1810b61aba9ed6) | feat(bob-launch): keep startup Queued via host proc status and repair stale notes | [sase-20w.3](sase-20w.3.md) | 2026-12-19 11:42:02 EST |
| sase-bob | [`sase-bob@6b452e7`](https://github.com/bobs-org/sase-bob/commit/6b452e7be68a9a40cc14a7b278cdd3b46a5d4210) | fix(bob-launch): harden startup reconciliation and add real-binding replay tests | [sase-20w.3](sase-20w.3.md) | 2026-12-19 12:21:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-20w.2][1] | Check dependency status and notes on phase bridge | 1 |
| read-by | [agent:sase-20w.3][2] | Need the phase scope and design file | 3 |
| read-by | [agent:sase-20w.3--esc_7821f207][2] | Re-read stranded phase bead including notes and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20w.3.md

<!-- sase:referenced-by:end -->
