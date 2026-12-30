# Bead: sase-27k.1.7 — Print another project's rules through an audited, trimmed view

[Bead Pages](../README.md) / [sase-27k.1](sase-27k.1.md) / sase-27k.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27k.plan.md) · **Assignee:** `sase-27k.1.7` · **Size:** medium
**Created:** 2026-12-29 13:13:46 EST · **Closed:** 2026-12-30 01:45:41 EST
**Plan:** [202612/cross\_project\_memory\_reads.md](https://github.com/sase-org/sase--plans/blob/main/202612/cross_project_memory_reads.md)

## Description

view: let `sase memory read -p` print a project's own rules without the SASE text the agent already has, and record exactly what was printed.

## Notes

[2026-12-30T06:45:33Z · sase-27k.1.7] PROPOSED FOLLOW-UP: Pre-existing GIT_EDITOR=false git rebase --continue failures (tracked by sase-200) — during sase tool run check (75bc0a4e8eeb2aa478c1de7c1c0ed247), all 21 lint/fmt/validate/docs stages and 13,640 tests passed; the 6 failures in test_axe_standing_store.py, test_bead_note_interrupt.py, and test_epic_launch_collision_chain.py all failed with "error: there was a problem with the editor 'false'" under ambient GIT_EDITOR=false and passed 36/36 when rerun with GIT_EDITOR=true.

[2026-12-30T06:45:41Z · sase-27k.1.7] Implemented the trimmed, audited AGENTS.md project-rules view (src/sase/memory/agents_view.py, src/sase/memory/agents_view_render.py), selector/render/audit/report/history/CLI wiring, docs/reference/cli/memory.md regeneration, and tests/memory/test_memory_agents_view.py. Verified via sase tool run check (75bc0a4e8eeb2aa478c1de7c1c0ed247: all 21 lint/fmt/validate/docs stages + 13,640 tests passed; the 6 failures are ambient GIT_EDITOR=false rebase-continue failures tracked by sase-200 and passed 36/36 with GIT_EDITOR=true), plus just _lint-toobig and live bob-cli (8.5 KB vs 14.6 KB) / fleet (1.5 KB) views.

## Dependencies

- **Depends on:** [sase-27k.1.6](sase-27k.1.6.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [sase-27k.1.8](sase-27k.1.8.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-27k.1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.7/README.md) | [sase-27k.1.7](sase-27k.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9c11c0f`](https://github.com/sase-org/sase/commit/9c11c0fed03ec7bd80efdaaed02401638d409f40) | feat(memory): print another project's rules through a trimmed AGENTS.md view | [sase-27k.1.7](sase-27k.1.7.md) | 2026-12-30 01:47:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-27k.1.7][1] | Verify all acceptance criteria before closing | 3 |
| read-by | [agent:sase-27k.1.8][2] | Check predecessor phase notes on pre-existing bead-sync failures | 1 |
| read-by | [agent:sase-27r--code][3] | Check the AGENTS.md renderer implementation phase for the measured startup footprint increase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.7/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.8/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27r.md

<!-- sase:referenced-by:end -->
