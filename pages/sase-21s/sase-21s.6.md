# Bead: sase-21s.6 — Mirror accounting, eviction and default-on

[Bead Pages](../README.md) / [sase-21s](README.md) / sase-21s.6

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7e.plan.md) · **Assignee:** `sase-21s.6` · **Size:** medium
**Created:** 2026-12-20 16:16:50 EST
**Plan:** [202612/git\_mirror\_cache.md](https://github.com/sase-org/sase--plans/blob/main/202612/git_mirror_cache.md)

## Description

evict: account mirror bytes in sase disk, evict by cap, TTL and pressure through the core decision, and turn the cache on by default.

## Notes

[2026-12-21T16:28:51Z · sase-21s.6] PROPOSED FOLLOW-UP: Resolve check blockers outside this phase: Symvision reports external sase-bob URI pragma mismatches in unchanged src/sase/agent/bead_binding.py and src/sase/bead/approved_launch.py; SASE validation reports the published sase-core-rs==0.44.2 floor below linked core 0.46.13 (124 capabilities).

[2026-12-21T16:42:39Z · sase-21s.6--1] PROPOSED FOLLOW-UP: Remove or re-key the two origin/master Justfile epic-symbol rows for default_mirror_cache_root and fallback_mirror_cache_root before closing this phase; local rows are already removed, but the close guard scans the default branch too.

## Dependencies

- **Depends on:** [sase-21s.4](sase-21s.4.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [sase-21s.8](sase-21s.8.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21s.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.6.md) | [sase-21s.6](sase-21s.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cec47d6`](https://github.com/sase-org/sase/commit/cec47d6a90f4ab4f5cca1d3ccc969571ebbb2085) | feat(git-mirror): add capped mirror cache reaping | [sase-21s.6](sase-21s.6.md) | 2026-12-21 11:44:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pg][1] | Assess whether the sase-21s epic swarm is stalled | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pg/README.md

<!-- sase:referenced-by:end -->
