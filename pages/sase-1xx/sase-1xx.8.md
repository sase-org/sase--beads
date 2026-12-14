# Bead: sase-1xx.8 — Add key in the composer

[Bead Pages](../README.md) / [sase-1xx](README.md) / sase-1xx.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6l.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6l.plan.md) · **Assignee:** `sase-1xx.8` · **Size:** medium
**Created:** 2026-12-13 19:18:38 EST · **Closed:** 2026-12-14 09:20:33 EST
**Plan:** [202612/multi\_project\_tags.md](https://github.com/sase-org/sase--plans/blob/main/202612/multi_project_tags.md)

## Description

composer: add the configurable add key to the project and model menus, with check marks, key hints, quiet notices, one-step undo, help text, docs, and PNG snapshots.

## Notes

[2026-12-14T14:20:07Z · sase-1xx.8] PROPOSED FOLLOW-UP: visual test fails on the clean base — tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_session_panel_monitor.py::test_agent_session_conversation_monitor_phase_png_snapshot asserts "MONITOR TURN" and fails identically on 3fd4a7907a without this change, so its golden is not known to be current. No flake or ci bead title matched it.

[2026-12-14T14:20:14Z · sase-1xx.8] PROPOSED FOLLOW-UP: the = and == menus read the model catalog on the UI thread at about 22 ms per call — peek_cached_model_completion_catalog rebuilds the alias views, and load_merged_config re-resolves the project layout 30 times per call. It runs once per keystroke and twice per accept. This phase reuses the rows for its hints, so it adds no reads.

[2026-12-14T14:20:20Z · sase-1xx.8] PROPOSED FOLLOW-UP: adding a [PR] row with no project in the prompt is refused — sase-core says it "can replace the current project but not join it" though there is none, while the plan has "no target: same as Replace". Either write the ref or reword the message in sase-core project_tag/add.rs. The docs do not claim it works.

[2026-12-14T14:20:27Z · sase-1xx.8] PROPOSED FOLLOW-UP: completion menu borders are close to unreadable in textual-dark — #prompt-completion draws its title and subtitle in $secondary, navy on near-black. This phase fixed only its own key hints (border-subtitle-color $text-muted); the other menus keep the old color.

[2026-12-14T14:20:33Z · sase-1xx.8] Added ace.keymaps.prompt_completion.add (alt+f) to the + project menu and the = / == model menus: check marks, configured-key border hints, notices, one-step undo, help, docs, schema, footprint, and the core pin moved to ca87db48. Verified: sase tool run check green (34a03d02910f; after it, one doc table cell changed and docs lint and format pass); 36 new add-key tests; 14 new PNG goldens inspected and clean in local time and UTC, 2 help goldens moved only their scrollbar; hints match full-catalog plans over 124 real menus. Live TUI in tmux with the C-a/M-a prefixes: added two projects and two models, undid each in one step, chooser said Launch 4 agents, cancelled.

[2026-12-14T14:20:55Z · sase-1xx.8] Correction to the closing note: test_completion_add_key.py holds 35 tests, not 36.

## Dependencies

- **Depends on:** [sase-1xx.4](sase-1xx.4.md) ✓ · ⧖ 2026-12-13
- **Depends on:** [sase-1xx.7](sase-1xx.7.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xx.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.8/README.md) | [sase-1xx.8](sase-1xx.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`370040e`](https://github.com/sase-org/sase/commit/370040eb2617e6f5ecd9d9c74651a1e052dca310) | feat(prompt): add a key that adds a project or model instead of replacing | [sase-1xx.8](sase-1xx.8.md) | 2026-12-14 09:22:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xx.8][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.8/README.md

<!-- sase:referenced-by:end -->
