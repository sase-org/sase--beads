# Bead: sase-1xa.2 — Record every TUI key under its catalog ID

[Bead Pages](../README.md) / [sase-1xa](README.md) / sase-1xa.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1m6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1m6.md) · **Assignee:** `sase-1xa.2` · **Size:** medium
**Created:** 2026-12-12 09:54:52 EST · **Closed:** 2026-12-12 11:20:08 EST
**Plan:** [202612/footprint\_evidence\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/footprint_evidence_fixes.md)

## Description

recorder: replace class-name scope guessing with declared scopes, alias actions whose names differ from their catalog IDs, record Copy-as picks and command-line keys, fix colliding prefix-mode keys, skip Textual's own editing actions, and add a parity test. Closes sase-1x7 and sase-1x9.

## Notes

[2026-12-12T16:19:19Z · sase-1xa.2] PROPOSED FOLLOW-UP: Custom-mode "action" keys never run — CustomModeMixin._run_custom_mode_action (src/sase/ace/tui/actions/custom_modes.py) calls the async run_action without awaiting it, so the coroutine is dropped. Confirmed live: the action did not run and Python warned "coroutine FootprintTuiMixin.run_action was never awaited". Shell-command custom keys are not affected.

[2026-12-12T16:19:27Z · sase-1xa.2] PROPOSED FOLLOW-UP: Enter is advertised but does nothing on the Machines and Memory lists — the focused OptionList consumes Enter before the pane binding is checked, and neither pane handles OptionSelected. Confirmed live for machines.show_agents (Enter is its only default key) and memory.follow_link (its other key, l, works). Snippets follow_relation uses the same list setup and is likely affected, not tested. Until fixed, tui:machines.show_agents has no working default key, so its Cold row means "key is broken", not "unwanted".

[2026-12-12T16:19:33Z · sase-1xa.2] HANDOFF to sase-1xa.4 — IDs repaired here beyond the list in the plan, so they need measured_from too: tui:app.stitches_view_selected, tui:app.plans_view_selected, tui:app.beads_view_selected, tui:app.files_view_selected (Enter on an Artifacts list never reached run_action; 0 hits in the 7 retained spool days); tui:artifacts.beads, tui:artifacts.patches, tui:artifacts.stitches (numbered jumps were filed as tui:app.show_artifacts_digit); tui:agents.show_deck.*, tui:agents.show_deck_other.*, tui:agents.show_last_deck, tui:agents.show_last_deck_other (deck picker picks); tui:command_line.scroll_transcript_down, tui:command_line.scroll_transcript_up; tui:tool_runs.cycle_subtab, tui:tool_runs.cycle_subtab_reverse, tui:tool_runs.toggle_scope, tui:tool_runs.focus_detail; tui:machines.focus_filter; tui:projects.default_project_action, tui:projects.jump_to_entry, tui:projects.clear_project_filter, tui:projects.cycle_subtab, tui:projects.cycle_subtab_reverse; tui:memory.history_toggle_hidden. The alias targets are the values of ids.TUI_ACTION_ALIASES. Clicks on the Artifacts description and relation panel also went unseen (tui:app.cycle_artifacts_description, tui:app.toggle_relation_panel), but their keys were always recorded.

[2026-12-12T16:20:08Z · sase-1xa.2] Every catalogued tui: ID can now be recorded (parity test, no exceptions), and every scoped binding resolves to a catalogued ID. Verified: sase tool run check passed (run 105a74cf90c6fe38c168d41565430e95); tests/footprint all pass; 26 of 28 new seam tests fail against the old recorder; recorder cost is about 1.4 us per action; bump and startup budget tests stay green. Fixed beyond the plan: keys that panes or focused lists consume before run_action, and deck/panel-layout picker picks; see the HANDOFF note for the IDs sase-1xa.4 must re-baseline. sase-1x7 and sase-1x9 are fixed and noted but left open, because this run was told to close only its own bead; the land agent can close both.

## Dependencies

- **Blocks:** [sase-1xa.4](sase-1xa.4.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xa.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.2/README.md) | [sase-1xa.2](sase-1xa.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`79ade3e`](https://github.com/sase-org/sase/commit/79ade3e406550776fc9255977bcac64c5793c180) | fix(footprint): record every TUI key under its catalog ID | [sase-1xa.2](sase-1xa.2.md) | 2026-12-12 11:21:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xa.2][1] | Confirm the phase closed | 2 |
| read-by | [agent:sase-1xa.3][2] | Verify the suggested descendants command runs | 1 |
| read-by | [agent:sase-1xa.4][3] | Phase handoff notes for sase-1xa.4 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.4/README.md

<!-- sase:referenced-by:end -->
