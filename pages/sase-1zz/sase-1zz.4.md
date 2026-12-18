# Bead: sase-1zz.4 — Publish sase-core, abandon burned v0.19.0, refresh PR

[Bead Pages](../README.md) / [sase-1zz](README.md) / sase-1zz.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o2.md) · **Assignee:** `sase-1zz.4` · **Size:** medium
**Created:** 2026-12-17 16:41:36 EST
**Plan:** [202612/publish\_next\_sase\_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md)

## Description

core-release-and-rehearse: orchestration and verification only (no repo commits expected); verify Master Gate and sase-core CI are green, cut or wait for the sase-core-rs PyPI release covering sase-core-revision.txt, confirm the live steward abandons burned v0.19.0, verify install-smoke, refresh PR #327 via publish.yml, and pass a full rehearse-mode release.yml run on the release branch.

## Notes

[2026-12-18T04:42:33Z · sase-1zz.4--6] PROPOSED FOLLOW-UP: Fix sase run / sase agent wait -a startup race. sase run spawns detached run_agent_runner and prints 'Agent started (PID ...)' ~0.8-1s before the child finishes Python startup (_BOOT_CODE_IDENTITY, imports) and writes agent_meta.json / submitted_prompt.md. Calling 'sase agent wait -a' immediately after 'sase run' therefore scans zero artifacts and exits 0 with 'nothing to wait for: no matching agents are currently running' while the child is still starting. Observed deterministically across all 4 exercise-legs in release.yml rehearse run 50210213481 (https://github.com/sase-org/sase/actions/runs/50210213481) and reproduced locally. Consider seeding bootstrap agent_meta.json in the spawner before returning or making sase agent wait account for in-flight spawns.

[2026-12-18T04:42:41Z · sase-1zz.4--6] PROPOSED FOLLOW-UP: Refresh 29 drifted TUI/pager PNG visual snapshots reported by advisory qualify-ci / visual-test job 154857774229 in release.yml rehearse run 50210213481 (https://github.com/sase-org/sase/actions/runs/50210213481/job/154857774229, report artifact 17189713984): 1475 passed, 1 skipped, 29 drifted (agents_deck_*, agents_jump_panel_*, agents_runner_slot_waits*, agents_tribe_panel_*, agents_waiting_session_child_120x40, models_panel_*, prompt_model_*, question_copy_panel_*, history_past-frame_dark_60x30). Advisory only; did not block qualify.

## Dependencies

- **Depends on:** [sase-1zz.2](sase-1zz.2.md) ✓ · ⧖ 2026-12-17
- **Depends on:** [sase-1zz.3](sase-1zz.3.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1zz.5](sase-1zz.5.md) ◐ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zz.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.4.md) | [sase-1zz.4](sase-1zz.4.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1b0e21d`](https://github.com/sase-org/sase/commit/1b0e21d8c842dde9b377d33490559a32451fcc69) | fix(tests): mock launch\_selection target availability in agy effort tests | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 19:36:07 EST |
| sase | [`473691b`](https://github.com/sase-org/sase/commit/473691b10aba4234f62a323d787efb8f86cfcb00) | fix(release): accept refs/tags/ prefix in sealed manifest abandonment check | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 20:02:51 EST |
| sase | [`27fb454`](https://github.com/sase-org/sase/commit/27fb4546e337836fad4257441ae5f3c32baf915f) | fix(release): skip release-run attempt check for abandoned and veto observations | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 21:14:27 EST |
| sase | [`5854e7d`](https://github.com/sase-org/sase/commit/5854e7dcd15db87c1a32792be1e80658375fcefc) | fix(release): wait for prompt artifacts before agent wait and list in exercise\_release | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 23:52:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zz.2][1] | Verify sase-1zz.4 depends on sase-1zz.2 without modification | 1 |
| read-by | [agent:sase-1zz.4--1][2] | Need phase scope, design file, and decisions for continuation | 1 |
| read-by | [agent:sase-1zz.4--3][2] | Check phase instructions, notes, and status for sase-1zz.4 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.4.md

<!-- sase:referenced-by:end -->
