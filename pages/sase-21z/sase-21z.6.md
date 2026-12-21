# Bead: sase-21z.6 — Watch all live, waiting, and recently finished rows

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.6` · **Size:** medium
**Created:** 2026-12-21 08:52:08 EST · **Closed:** 2026-12-21 13:10:36 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

watch-coverage: widen the watch-prune predicate to _LIVE_FILE_REFRESH_STATUSES with a post-stop_time grace for terminal rows, and add a bounded rotating stat batch of visible terminal dirs to the in-flight poll.

## Notes

[2026-12-21T17:41:23Z · sase-21z.6] Verified: live/waiting/plan-review/STARTING rows keep inotify; 10-minute post-stop_time grace; in-flight-first 256-watch cap; wrapping 32-dir terminal poll of visible rows and session ancestors; first-obs seeds cache for terminal statuses; cache retains full terminal pool; quiet ticks schedule no reload. 47 focused tests passed; just fix green; epic-symbols clean. Host just check is the remaining gate.

[2026-12-21T18:07:15Z · sase-21z.6--1] PROPOSED FOLLOW-UP: just check lint (symvision) fails identically on clean HEAD once sase-bob is open — unused public projected_detail_row_version and provider_badge_markup (sase-21y) plus DismissedLookupIndex/dismissed_lookup_for_snapshot leftover from closed sase-21z.2; the five URI pragma misses on ToolRun 7dec2d52 are sase-20b and clear after sase repo open sase-bob

[2026-12-21T18:07:33Z · sase-21z.6--1] Verified: live/waiting/plan-review/STARTING rows keep inotify; 10-minute post-stop_time grace; in-flight-first 256-watch cap; wrapping 32-dir terminal poll of visible rows and session ancestors; first-obs seeds cache for terminal statuses; cache retains full terminal pool; quiet ticks schedule no reload. 47 focused tests passed; ruff/mypy on changed files clean; just fix green; epic-symbols none. just check lint (symvision) matches clean HEAD after sase-bob open (sase-21y + DismissedLookupIndex leftovers; URI misses were sase-20b). Parent epic and sase-21z.7 untouched.

[2026-12-21T18:10:36Z · sase-21z.6--1] Closed by explicit `sase stitch create -B close` after create_commit landed a9815610f3 ("feat(ace): watch live, waiting, and recently finished Agents rows"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-21z.6` if more work remains.

## Dependencies

- **Depends on:** [sase-21z.5](sase-21z.5.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-21z.7](sase-21z.7.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21z.6.md) | [sase-21z.6](sase-21z.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a981561`](https://github.com/sase-org/sase/commit/a9815610f36f22aa9512464112369804df9c33a5) | feat(ace): watch live, waiting, and recently finished Agents rows | [sase-21z.6](sase-21z.6.md) | 2026-12-21 13:09:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21z.6--1][1] | Need the phase scope, notes, and design after just check failed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21z.6.md

<!-- sase:referenced-by:end -->
