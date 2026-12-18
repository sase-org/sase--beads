# Bead: sase-208.6 — Implement Legend Review modal, R research preview, inbox badges, and Plans/Beads/Agents TUI surfaces

[Bead Pages](../README.md) / [sase-208](README.md) / sase-208.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.78.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.78.plan.md) · **Assignee:** `sase-208.6` · **Size:** medium
**Created:** 2026-12-18 10:25:18 EST · **Closed:** 2026-12-18 17:53:00 EST
**Plan:** [202612/legend\_plan\_tier.md](https://github.com/sase-org/sase--plans/blob/main/202612/legend_plan_tier.md)

## Description

tui-review-and-panes: build ✵ Legend Review modal with research subheader and R quick-preview, 📜 [legend] inbox/toast styling, Plans/Beads/Agents legend projection and tier:legend filtering, and help modal updates.

## Notes

[2026-12-18T22:52:53Z · sase-208.6] PROPOSED FOLLOW-UP: tools/check_epic_symbol_freshness fails on clean base 6bc596313dc5eb99a38fee1b0d778a4c013dbd1b — sase-209.3 closed-bead --epic-symbol rows (and corresponding RelaunchHold* symbols in src/sase/bead/relaunch_hold.py) exist on local HEAD and are removed upstream in 05b857bc8c1b2ff6a1891118fa1ee7ddc05a2f4d (no open tracking task bead found)

[2026-12-18T22:53:00Z · sase-208.6] Implemented Phase 6 tui-review-and-panes (Legend Review modal with research subheader and R quick-preview, inbox/toasts/enter labels, Plans pane styling/narrow layout/search/grouping, Beads/BeadPreview legend & research display, Agents tab LEGEND* statuses, Help modal) and verified mypy (6948+111 files), ruff, keep-sorted, docs-lint, model-policy, sase validate, committed plans validation, symvision (clean on Phase 6 code), and affected pytest suites (778 tests passed across final batches); recorded clean-base sase-209.3 epic-symbol freshness failure as PROPOSED FOLLOW-UP.

## Dependencies

- **Depends on:** [sase-208.3](sase-208.3.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [sase-208.8](sase-208.8.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-208.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.6/README.md) | [sase-208.6](sase-208.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9e752ed`](https://github.com/sase-org/sase/commit/9e752ed1b6bde49a07462fbaf1dd97b66ce62862) | feat(tui): add legend plan review modal and pane surfaces | [sase-208.6](sase-208.6.md) | 2026-12-18 17:54:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-208.6][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.6/README.md

<!-- sase:referenced-by:end -->
