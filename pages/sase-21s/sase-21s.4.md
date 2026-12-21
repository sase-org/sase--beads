# Bead: sase-21s.4 — Bare mirror cache for gh opens

[Bead Pages](../README.md) / [sase-21s](README.md) / sase-21s.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7e.plan.md) · **Assignee:** `sase-21s.4` · **Size:** medium
**Created:** 2026-12-20 16:16:49 EST · **Closed:** 2026-12-21 10:26:02 EST
**Plan:** [202612/git\_mirror\_cache.md](https://github.com/sase-org/sase--plans/blob/main/202612/git_mirror_cache.md)

## Description

mirror: add the per-host bare mirror cache with per-key locks, register the ws_external_git_source hook, and serve gh: opens as hardlinked standalone clones with fallback.

## Notes

[2026-12-21T14:43:52Z · sase-21s.4] Apollo sweeper (hosts/apollo/disk-sweep) denylists ~/.cache/sase, so $XDG_CACHE_HOME/sase/git-mirrors/v1 is not swept. A sweep of other ~/.cache trees would only cost a warm fetch; in-flight clones fall back to standalone.

[2026-12-21T14:47:20Z · sase-21s.4] Landed the per-host bare mirror cache: workspace.git_mirror_cache (default false), $XDG_CACHE_HOME/sase/git-mirrors/v1 with 0700 and same-device fallback, per-key EX/SH locks, cold-fetch permit, ws_external_git_source hook, and gh: git clone --local serve with floor-never-fallback. Core pin b002857b86cafb81f75d74fb768ce1f10915d0c0. tests/workspace_provider/test_git_mirror.py covers concurrent opens, live-clone survival, force-push/tag-delete/default-branch switch, failed-fetch no stale dest, old-plugin fallback, cross-device, and floor writes-nothing.

[2026-12-21T15:25:10Z · sase-21s.4--1] PROPOSED FOLLOW-UP: just check lint (symvision) URI pragmas fail until sase-bob is opened — tracked by sase-20b (stale/missing external-repo checkout). After sase repo open sase-bob, remaining unused-public ACE leftovers are sase-21y (projected_detail_row_version, provider_badge_markup). Both reproduce on clean HEAD 5aeb092e6a; this phase did not touch those files.

[2026-12-21T15:26:02Z · sase-21s.4--1] Landed per-host bare mirror cache for gh: opens: workspace.git_mirror_cache (default false), XDG cache root with 0700 and same-device fallback, per-key EX/SH locks, cold-fetch permit, ws_external_git_source hook, git clone --local serve, floor never falls back. Core pin b002857b86cafb81f75d74fb768ce1f10915d0c0. tests/workspace_provider/test_git_mirror.py 28 tests passed (114 with hookspec/store). Privatized in-file helpers; --epic-symbol rows keyed to sase-21s.5/.6. just _lint-symvision after sase repo open sase-bob reports only sase-21y ACE leftovers on clean HEAD. Apollo sweeper denylists ~/.cache/sase.

## Dependencies

- **Depends on:** [sase-21s.2](sase-21s.2.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [sase-21s.3](sase-21s.3.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [sase-21s.5](sase-21s.5.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [sase-21s.6](sase-21s.6.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21s.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.4.md) | [sase-21s.4](sase-21s.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8fc0132`](https://github.com/sase-org/sase/commit/8fc013270b91cbae1f10961285ee42284281365a) | feat(workspace): add per-host bare Git mirror cache for gh: opens | [sase-21s.4](sase-21s.4.md) | 2026-12-21 10:27:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pg][1] | Assess whether the sase-21s epic swarm is stalled | 1 |
| read-by | [agent:sase-21s.4--1][2] | Need the phase scope, notes, and design after failed just check | 1 |
| read-by | [agent:sase-21s.5][3] | See what mirror phase landed and its notes | 1 |
| read-by | [agent:sase-21s.6--esc_f7973039][4] | Check whether the precursor phase documented fetch permit cleanup and mirror directory audit issues seen on the phase 6 CI run | 1 |
| read-by | [agent:sase-21z.4][5] | See whether git-mirror leftover audit failures were recorded as follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pg/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.4.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21s.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.6.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.4/README.md

<!-- sase:referenced-by:end -->
