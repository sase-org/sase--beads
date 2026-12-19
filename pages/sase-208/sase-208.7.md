# Bead: sase-208.7 — Add legend CLI support, stats rendering, /sase\_plan skill guidance, and opt-in memory updates

[Bead Pages](../README.md) / [sase-208](README.md) / sase-208.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.78.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.78.plan.md) · **Assignee:** `sase-208.7` · **Size:** small
**Created:** 2026-12-18 10:25:18 EST · **Closed:** 2026-12-18 18:09:18 EST
**Plan:** [202612/legend\_plan\_tier.md](https://github.com/sase-org/sase--plans/blob/main/202612/legend_plan_tier.md)

## Description

cli-stats-skills-docs: update sase plan validate/list/show/search/approve CLI, render Legend counts in sase stats and TUI Statistics, update src/sase/macros/skills/sase_plan.md, and apply update_plan_memory if accepted.

## Notes

[2026-12-18T23:06:45Z · sase-208.7--1] PROPOSED FOLLOW-UP: Fix pre-existing mypy errors on master from sase-208.5 (05b857bc8c) — 4 errors in src/sase/artifact_links/derive/_plan_research.py:34, src/sase/bead/plan_archive_doctor.py:457, src/sase/bead/_cli_work_from_plan_transaction.py:88, and src/sase/scripts/sase_clan_summary_epic.py:346

[2026-12-18T23:06:51Z · sase-208.7--1] PROPOSED FOLLOW-UP: Remove unnecessary sase-209 --epic-symbol entries in Justfile — 10 sase-209(...) entries from 65fd0273c7 fail just _lint-symvision on origin/master because their symbols are already properly used (sase-209.land currently active)

[2026-12-18T23:09:18Z · sase-208.7--1] Closed by explicit `sase stitch create -B close` after create_commit landed 18e8ebf25c ("feat(plan,stats): add legend CLI, stats, skill, and memory support"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-208.7` if more work remains.

## Dependencies

- **Depends on:** [sase-208.3](sase-208.3.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [sase-208.8](sase-208.8.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-208.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-208.7.md) | [sase-208.7](sase-208.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`18e8ebf`](https://github.com/sase-org/sase/commit/18e8ebf25cb42a4ac0e315c4da559dfc714a3f6e) | feat(plan,stats): add legend CLI, stats, skill, and memory support | [sase-208.7](sase-208.7.md) | 2026-12-18 18:08:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-208.6][1] | Check phase 7 file boundaries | 1 |
| read-by | [agent:sase-208.7--1][2] | Verify phase scope, decisions, and design requirements for sase-208.7 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.6/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-208.7.md

<!-- sase:referenced-by:end -->
