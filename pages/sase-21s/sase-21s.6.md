# Bead: sase-21s.6 — Mirror accounting, eviction and default-on

[Bead Pages](../README.md) / [sase-21s](README.md) / sase-21s.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7e.plan.md) · **Assignee:** `sase-21s.6` · **Size:** medium
**Created:** 2026-12-20 16:16:50 EST · **Closed:** 2026-12-21 12:03:36 EST
**Plan:** [202612/git\_mirror\_cache.md](https://github.com/sase-org/sase--plans/blob/main/202612/git_mirror_cache.md)

## Description

evict: account mirror bytes in sase disk, evict by cap, TTL and pressure through the core decision, and turn the cache on by default.

## Notes

[2026-12-21T16:28:51Z · sase-21s.6] PROPOSED FOLLOW-UP: Resolve check blockers outside this phase: Symvision reports external sase-bob URI pragma mismatches in unchanged src/sase/agent/bead_binding.py and src/sase/bead/approved_launch.py; SASE validation reports the published sase-core-rs==0.44.2 floor below linked core 0.46.13 (124 capabilities).

[2026-12-21T16:42:39Z · sase-21s.6--1] PROPOSED FOLLOW-UP: Remove or re-key the two origin/master Justfile epic-symbol rows for default_mirror_cache_root and fallback_mirror_cache_root before closing this phase; local rows are already removed, but the close guard scans the default branch too.

[2026-12-21T17:03:28Z · sase-21s.6--esc_f7973039] PROPOSED FOLLOW-UP: Reconcile the four unused ACE symbols from Master Gate job 156921457287 on df38707f9f, the parent of the mirror eviction commit. DismissedLookupIndex and dismissed_lookup_for_snapshot come from _loading_delta_scaled.py. The other two (projected_detail_row_version and provider_badge_markup) are tracked by sase-21y. The three files containing these symbols are unchanged by this phase. The separate prompt-pane failure on cec47d6a90 matches sase-1ze.

[2026-12-21T17:03:36Z · sase-21s.6--esc_f7973039] Verified cec47d6a90 on origin/master, including removal of both cache-root rows from Justfile (note #2 resolved). Corrected per-mirror reclaimed bytes on apply, privatized internal mirror helpers, registered the fetch pool cleanup horizon and reviewed the three mirror directory operations. 124 focused tests passed, including both CI audit failures. Isolated real-core previews and applies agreed for cap, idle TTL, pressure and keep, preserving hardlinked data. Ruff, targeted mypy, git diff --check and sase bead epic-symbols sase-21s.6 passed with no entries. Earlier check 11f81e338fa070fe7667a3bac369f9a3 lost its wrapper. Check f30eb821f5d246c4950472f9874f0acb stopped before scoped tests on four pre-existing ACE Symvision findings (two labeled NEW, all four confirmed on df38707f9f). No remaining mirror findings. Note #1 preserved. The sase-bob URI errors cleared with the linked checkout open, and the published 0.44.2 vs linked 0.46.13 core discrepancy was advisory.

## Dependencies

- **Depends on:** [sase-21s.4](sase-21s.4.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [sase-21s.8](sase-21s.8.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21s.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.6.md) | [sase-21s.6](sase-21s.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cec47d6`](https://github.com/sase-org/sase/commit/cec47d6a90f4ab4f5cca1d3ccc969571ebbb2085) | feat(git-mirror): add capped mirror cache reaping | [sase-21s.6](sase-21s.6.md) | 2026-12-21 11:44:53 EST |
| sase | [`bb853e8`](https://github.com/sase-org/sase/commit/bb853e8498dcea2647132ad93e1b8a7e0a280239) | fix(git-mirror): report reclaimed bytes per eviction and cover cleanup audits | [sase-21s.6](sase-21s.6.md) | 2026-12-21 12:05:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pg][1] | Assess whether the sase-21s epic swarm is stalled | 1 |
| read-by | [agent:sase-21s.6--1][2] | Need phase scope, prior notes, and current completion state | 2 |
| read-by | [agent:sase-21s.6--esc_f7973039][2] | Resume the stranded phase, review follow-ups and check scope before closing | 2 |
| read-by | [agent:sase-221.1][3] | Check whether the existing Symvision follow-up tracks the current lint leftovers | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pg/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.6.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.1/README.md

<!-- sase:referenced-by:end -->
