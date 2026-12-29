# Bead: sase-26h.1.8 — Standing tasks in the TUI

[Bead Pages](../README.md) / [sase-26h.1](sase-26h.1.md) / sase-26h.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.8` · **Size:** medium
**Created:** 2026-12-27 23:42:11 EST · **Closed:** 2026-12-28 14:22:39 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

## Description

tui: fold runs under their standing task in the Beads list, show its state and newest runs in the detail and preview panes, and update the screenshots.

## Notes

[2026-12-28T19:22:20Z · sase-26h.1.8] Integration for record and brakes: ChopConfig.runs_per_day (default 12) is parsed from runs.per_day, only so the TUI can show the limit. Fold it into the full runs config when that lands. sase/axe/standing_detail.py maps run beads to the core recent_runs wire (_run_wire) and reads started_today and set_aside from decide_standing_start; reuse or replace that mapping rather than adding a second one. It cannot fill missed_items yet, because no bead field holds them, so a partial fix counts against every item of the run. Agent.launch_bead_id shows a run bead under Beads on the Agents tab.

[2026-12-28T19:22:29Z · sase-26h.1.8] PROPOSED FOLLOW-UP: agents_archive_help_120x40.png was already stale on clean e91a205b19 — just fix-tui-screenshots --check on test_ace_png_snapshots_agents_archive_states.py reports drift there without this phase. Refreshed here, so only the question of why it landed stale remains.

[2026-12-28T19:22:39Z · sase-26h.1.8] Beads list folds runs under a standing task with its glyph and state, and unfolds the newest 20 plus a count. Detail, preview reader and prompt card show the state, last check, today's count against the limit, set-aside items and RUNS. z pauses with a reason or resumes; footer, help and docs updated, no new key. Agents of a run list its bead on the Agents tab. Scheduler facts load off the UI thread for the selected task only. sase tool run check 61cb339bb892ec7ac55b7ac577480897 passed. Full fix-tui-screenshots applied 1256 images with 4 changed, all inspected; new images also checked with TZ=UTC. 18 new tests, several on a real temporary bead store. No live standing task exists yet, so the TUI was not tried against production data. No epic symbols.

## Dependencies

- **Depends on:** [sase-26h.1.4](sase-26h.1.4.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.8/README.md) | [sase-26h.1.8](sase-26h.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9bbfdd4`](https://github.com/sase-org/sase/commit/9bbfdd4b736140571ad6fc3ea85dab3821cb5a04) | feat(tui): show standing tasks and their runs in the Beads pane | [sase-26h.1.8](sase-26h.1.8.md) | 2026-12-28 14:24:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26h.1.4][1] | Check sibling landing state for phase 4 | 1 |
| read-by | [agent:sase-26h.1.8][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.8/README.md

<!-- sase:referenced-by:end -->
