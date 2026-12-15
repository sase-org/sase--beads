# Bead: sase-1w1.4 — Turn silent sidecar connect and sync failures into one actionable row each

[Bead Pages](../README.md) / [sase-1w1](README.md) / sase-1w1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1i2.md) · **Assignee:** `sase-1w1.4` · **Size:** medium
**Created:** 2026-11-29 14:32:03 EST · **Closed:** 2026-11-29 15:53:24 EST
**Plan:** [202611/athena\_notification\_storm\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/athena_notification_storm_fixes.md)

## Description

sidecar_alerts: the connect leg records a typed repo-missing reason with its remedy, the protection label shows that remedy, and connect or role-sync streaks raise one standing row each that clears on recovery.

## Notes

[2026-11-29T19:52:14Z · sase-1w1.4] MEASURE: sidecar_auto_sync_schedule.json before-counters — 30 entries; roost:__connect__ failures=98 (legacy, no last_reason); bob-cli:plans failures=96; sase:plans failures=1531; announced_connect=0 announced_skip=0. New last_reason/last_status fields are empty on live entries until the next chop tick writes them.

[2026-11-29T19:52:20Z · sase-1w1.4] SCAN: enabled-project primary plans clones have one untracked *.plan-decisions.json: sase sase/repos/plans/202610/closed_bead_launch_attach.plan-decisions.json (mtime 2026-10-16 13:03, older than sase-1rg.4 2026-11-06). No sheet newer than sase-1rg.4. Gate will add/commit/push that one file. Hands off bob-cli (sase-1vu).

[2026-11-29T20:53:16Z · sase-1w1.4] PROPOSED FOLLOW-UP: scoped check 122 NEW publication tests fail on clean HEAD with unsupported publication recovery wire schema_version 1 after sase-core-rs 0.45.1 rebuild — not sidecar_alerts. Reproduced stash-clean: test_drain_timing_error_class_derives_from_error and test_select_publication_drain_no_match_is_empty. Lint/fmt/mypy/symvision passed. A couple drain nodes also cite sase-1u4 / sase-1va.

[2026-11-29T20:53:24Z · sase-1w1.4] Typed SddSidecarRepoMissingError on not_found, schedule last_reason/missing/first_failed_at, standing sidecar-auto-sync rows (connect + 6h role streak, +1 on missing-set change, never resurface), repo_missing protection label, read-only porcelain. Tests: auto_init, schedule round-trip, alerts, chop persist/open/dismiss, label. Docs: scheduler-default-routines, notification-types, sdd-storage. Measure: roost connect 98, bob-cli:plans 96, sase:plans 1531. Scan: only untracked plan-decisions is the Oct 16 closed_bead_launch_attach sheet (older than sase-1rg.4). sase tool run check lint green; 122 NEW publication schema_version failures reproduce on clean HEAD (see note).

[2026-11-30T11:50:15Z · sase-1w1.4] CLOSED-BEAD LAUNCH: agent sase-1w1.4 launched against this closed bead; status left closed.
Launch submitted 2026-11-30T11:49:09.161639Z; run 20261130064910.
Prior close: 2026-11-29T20:53:24Z · done.

[2026-11-30T11:51:22Z · sase-1w1.4] Relaunch verification: phase work landed in b2d84f855d on master (typed SddSidecarRepoMissingError, schedule last_reason/missing fields, standing connect + 6h role-streak rows, repo_missing protection label, docs in scheduler-default-routines.md where the sidecar auto-sync section lives). Gated cleanup landed upstream as plans 2556bd453 (closed_bead_launch_attach.plan-decisions.json). 62 phase tests pass on HEAD; no epic-symbol leftovers. Nothing redone.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.4/README.md) | [sase-1w1.4](sase-1w1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`b2d84f8`](https://github.com/sase-org/sase/commit/b2d84f855d8de7c46d153391c502b77bff9ea607) | feat(sidecar): raise standing alerts for missing and skipped sidecars | [sase-1w1.4](sase-1w1.4.md) | 2026-11-29 21:13:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w1.4][1] | Need the phase scope and design file | 6 |
| read-by | [agent:sase-1w1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.4.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.land/README.md

<!-- sase:referenced-by:end -->
