# Bead: sase-21s.4 — Bare mirror cache for gh opens

[Bead Pages](../README.md) / [sase-21s](README.md) / sase-21s.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7e.plan.md) · **Assignee:** `sase-21s.4` · **Size:** medium
**Created:** 2026-12-20 16:16:49 EST
**Plan:** [202612/git\_mirror\_cache.md](https://github.com/sase-org/sase--plans/blob/main/202612/git_mirror_cache.md)

## Description

mirror: add the per-host bare mirror cache with per-key locks, register the ws_external_git_source hook, and serve gh: opens as hardlinked standalone clones with fallback.

## Dependencies

- **Depends on:** [sase-21s.2](sase-21s.2.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [sase-21s.3](sase-21s.3.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [sase-21s.5](sase-21s.5.md) ◐ · ⧖ 2026-12-20
- **Blocks:** [sase-21s.6](sase-21s.6.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21s.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21s.4/README.md) | [sase-21s.4](sase-21s.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pg][1] | Assess whether the sase-21s epic swarm is stalled | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pg/README.md

<!-- sase:referenced-by:end -->
