# Bead: sase-1bt — sase tool in the TUI: live ⚒ chips, the ⚒ Runs card, and the Admin Center Tools pane

[Bead Pages](../README.md) / sase-1bt

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0tc](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0tc.md) · **Assignee:** `sase-1bt.land`
**Created:** 2026-09-27 18:32:32 EDT · **Closed:** 2026-09-28 15:34:28 EDT
**Plan:** [202609/tool\_runs\_tui\_surfaces.md](https://github.com/sase-org/sase--plans/blob/main/202609/tool_runs_tui_surfaces.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/tool_runs_tui_surfaces.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/tool_runs_tui_surfaces.md

<!-- sase:links:end -->

## Description

A live ToolRun shows on the row that owns it with its stage progress, and turns red when it goes silent. The selected node's header says whether its latest check added NEW failures. The Tools deck gains a ⚒ Runs card with a stage waterfall, triage items, and a log tail. LLM Calls, the slow-tool list, and monitor/proc Context cards link to the run instead of copying it. An Admin Center Tools pane covers project-wide runs, failure groups, the catalog, stopping a run, starting a named tool, and the -H settlement notification. Everything reads a slim sase-core projection and never reconciles or shells out on a UI path.

## Notes

[2026-09-28T06:22:58Z · sase-1bc.6.1.6.3--1] DISCOVERED ISSUE: tests/test_timezone_display_guard.py::test_no_system_clock_display_sites now also flags src/sase/tool/view_vocabulary.py:131 (datetime.fromtimestamp(settled_ts).strftime("%H:%M")), added by sase-1bt.3. Same process-clock display class as sase-1bp. Reproduced on tool run dc98c07a621b8d5776ca76e691f7f6b8. Route through sase.core.time (format_local).

[2026-09-28T10:13:06Z · 0tf] DISCOVERED ISSUE (found while landing sase-1bc.6.1.6, master 5b409a5aa3): the Admin Center Tools pane 'Open Agent' key (a) can never reveal its agent. action_jump_to_agent in src/sase/ace/tui/modals/tool_runs_pane.py (added by 8c134b8169, sase-1bt.10) passes the run's plain agent-name string to app._reveal_agent_row, whose target is a MemberIdentity tuple (AgentType, name, suffix); prepare_agent_navigation_target matches agent.identity == target, so every press fails, toasts 'Tool run agent roster changed; jump cancelled', and leaves the user on the Agents tab with nothing selected, with agent_tabs on or off. tests/ace/tui/test_tool_runs_pane.py only asserts the key name. Fix: resolve the name to a row first the way _monitor_jump_agent does (src/sase/ace/tui/modals/procs_pane_agent_jump.py: search _agents_with_children when agent_tabs_enabled(), else _agents; match agent_name), pass that row's .identity to _reveal_agent_row (which already switches agent tabs and restores on failure), toast 'No agent row for <name>' on a miss, and add a test that drives the real reveal path.

[2026-09-28T10:13:17Z · 0tf] DISCOVERED ISSUE (found while landing sase-1bc.6.1.6, master 5b409a5aa3): _apply_tool_runs_snapshot in src/sase/ace/tui/tool_runs/loader.py (added by 4f09a28ea1, live row chips) walks every row in _agents_with_children and calls _try_patch_agent_row for each row with a live run. _try_patch_agent_row (actions/agents/_display_panel_patches.py) returns False for any row not in the rendered _agents list and whenever current_tab != 'agents', so needs_rebuild fires and forces _refresh_agents_display(list_changed=True) on every drift-probe apply (~2s while runs are live) that changes nothing visible. With agent_tabs on, any live run owned by an agent on another agent tab triggers this; with the flag off, children hidden under collapsed folds and any time the user is on another top-level tab do. Fix: only patch rows present in the rendered _agents (build visible = {a.identity for a in _agents} and skip others), and return early when current_tab != 'agents'; hidden rows repaint on their next normal rebuild. Add a test with a live run on an off-tab/hidden row asserting no full rebuild.

[2026-09-28T18:34:30Z · sase-1bt.land] LAND TRIAGE (sase-1bt.land, master 916156f887). PROPOSED FOLLOW-UP outcomes: [sase-1bt.1 #1, sase-1bt.2 #1 clippy launch_scratch_liveness] declined: fixed upstream in sase-core (repeat_n now used; d437782/1fee641). [sase-1bt.1 #2 verdict request-building dedup] filed sase-1c8 (feature, medium, related sase-1ah). [sase-1bt.3 #1 wire schema-34 pins] declined: test_agent_alias_history_wire/test_agent_output_variable_history_wire pass on master after core-pin bump d56e5dfa5f. [sase-1bt.3--1 #2, sase-1bt.6--1 #2, sase-1bt.11--2 #4 base-tree full-suite failures] declined: pre-existing, owned by other epics; sampled tests (agent_completion, repeat_env, timezone guard, real_opener_resume[updates], completion candidates) all pass on master now. [sase-1bt.4 #1 test_agent_completion] declined: passes on master. [sase-1bt.5 #1 confirm just check green] carried into the land tale's verification. [sase-1bt.5 #2, sase-1bt.8 #3 live screenshot inspection] covered by sase-1bt.12 goldens (26 PNGs inspected); land tale re-inspects the jump paths live. [sase-1bt.6 #1 ctrl_j flake] duplicate: +1 on sase-1a7. [sase-1bt.8 #1 timezone guard] resolved in-epic (view_vocabulary/blocks use format_local; test passes); also closes epic note #1. [sase-1bt.8 #2 header half-page scroll test] declined: passes on master (b536e0c267). [sase-1bt.9 #1 run-link click + v hint jumps] epic work: planned in the land tale. [sase-1bt.11--1 #1 sase-1bu.5 symbols] resolved by sase-1bt.11--1 itself (#3). [sase-1bt.12 #1 test_config_schema tool_runs keymap] epic-caused (sase-1bt.11 added stop_run/run_tool without schema); fixed by lander in src/sase/config/sase.schema.json, test passes. [sase-1bt.13 #1 glossary text] filed memory task sase-1c9 (plan forbade memory edits; related sase-1bg). [sase-1bt.13 #2 init memory drift] declined: fixed by 73eaa9fab0, sase init memory --check exits 0. Flag bead sase-1bv re-closed (removal landed in 02ff49120f; check_feature_flags clean). Epic notes #2 (Tools-pane a jump) and #3 (snapshot apply rebuild storm) verified still present: epic work, planned in the land tale along with Failures enter/a, OpenToolRun Runs-block selection, and focus-target view switch.

[2026-09-28T19:34:28Z · sase-1bt.land] Land tale complete. Land agent verified all 13 phases and triaged (sase-1c8/sase-1c9 filed, sase-1a7 +1, upstream fixes declined). Gaps fixed here: (A) shared reveal_tool_run_block/reveal_selected_node_run with owner-first matching, pending selection across the Tools document load, no store/log I/O; (B) Admin Runs a jumps to the run's block via the helper, Failures enter lists affected runs newest-first/bounded with last_run_id fallback, Failures a jumps to newest resolvable run, pane passes runs_limit=20 with old-core fallback; (C) sase-core opt-in runs_limit/affected_runs on tool_run_failures, default output byte-identical, Rust tests for off-by-default/bounded/newest-first/distinct, core sase tool run check passed; (D) dedicated sase_toolrun_jump meta key (no more bogus block anchors), LLM Calls and Context click-to-jump via posted ToolRunJumpRequested, v hint mode lists ⚒ run jumps alongside run-log targets with toolrun-jump branch before the file fallback, all links_jumps symbols have real consumers; (E) OpenToolRun activates Runs card and selects block, focus_tool_run switches to Runs first and modal clears stale focus target (sase-189 closed); (F) glance apply returns early off the Agents tab, patches only visible rows, patches newly settled chips, rebuilds only on visible-patch failure. Schema stop_run/run_tool entries added. Tests: 105 passed across the five tool-run suites (real jump paths, no reconcile), visual admin-failures golden rebaselined for the affected-runs detail and check-clean, ruff/mypy clean, direct symvision clean with zero epic symbols.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1bt.1](sase-1bt.1.md) | Live glance, node summaries, brief lists, and the verdict bucket in sase-core | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1bt.10](sase-1bt.10.md) | Admin Center Tools pane with Runs, Failures, and Catalog views | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1bt.11](sase-1bt.11.md) | Stop, run from the catalog, OpenToolRun notifications, Procs decode, and palette | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1bt.12](sase-1bt.12.md) | Remove ace\_tool\_runs, add goldens, inspect live, and bench | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1bt.13](sase-1bt.13.md) | User docs for ToolRuns in the TUI | ✓ closed | small | 2026-09-27 | 1 | 1 |
| [sase-1bt.2](sase-1bt.2.md) | Per-run detail projection with stage timeline and witness counts in sase-core | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1bt.3](sase-1bt.3.md) | Python adapter, state vocabulary, beta flag, shared log tail, and the chop glyph move | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1bt.4](sase-1bt.4.md) | ToolRun glance snapshot service and live-only ⚒ row chips | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1bt.5](sase-1bt.5.md) | Selection-scoped ⚒ header chip, Tool runs field, and copyable run ids | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1bt.6](sase-1bt.6.md) | Tools becomes a two-card deck with ⚒ Runs first | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1bt.7](sase-1bt.7.md) | Full ⚒ Runs block anatomy - waterfall, triage, log tail, and honest absence | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1bt.8](sase-1bt.8.md) | Live run blocks - in-flight stages, pending stages, follow and hold | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1bt.9](sase-1bt.9.md) | Link LLM Calls, the slow-tool list, and Context cards to the run | ✓ closed | medium | 2026-09-27 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1bt: sase tool in the TUI: live ⚒ chips, the ⚒ Runs card, and the Admin Center Tools pane [closed]"]
    n1["sase-1bt.1: Live glance, node summaries, brief lists, and the verdict bucket in sase-core [closed]"]
    n2["sase-1bt.10: Admin Center Tools pane with Runs, Failures, and Catalog views [closed]"]
    n3["sase-1bt.11: Stop, run from the catalog, OpenToolRun notifications, Procs decode, and palette [closed]"]
    n4["sase-1bt.12: Remove ace_tool_runs, add goldens, inspect live, and bench [closed]"]
    n5["sase-1bt.13: User docs for ToolRuns in the TUI [closed]"]
    n6["sase-1bt.2: Per-run detail projection with stage timeline and witness counts in sase-core [closed]"]
    n7["sase-1bt.3: Python adapter, state vocabulary, beta flag, shared log tail, and the chop glyph move [closed]"]
    n8["sase-1bt.4: ToolRun glance snapshot service and live-only ⚒ row chips [closed]"]
    n9["sase-1bt.5: Selection-scoped ⚒ header chip, Tool runs field, and copyable run ids [closed]"]
    n10["sase-1bt.6: Tools becomes a two-card deck with ⚒ Runs first [closed]"]
    n11["sase-1bt.7: Full ⚒ Runs block anatomy - waterfall, triage, log tail, and honest absence [closed]"]
    n12["sase-1bt.8: Live run blocks - in-flight stages, pending stages, follow and hold [closed]"]
    n13["sase-1bt.9: Link LLM Calls, the slow-tool list, and Context cards to the run [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n0 --> n13
    n1 -.-> n6
    n1 -.-> n7
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n6 -.-> n11
    n7 -.-> n8
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n11
    n11 -.-> n2
    n11 -.-> n12
    n11 -.-> n13
    n12 -.-> n4
    n13 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1bt.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bt.1/README.md) | [sase-1bt.1](sase-1bt.1.md) | 1 |
| [bbugyi200.athena.sase-1bt.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bt.10/README.md) | [sase-1bt.10](sase-1bt.10.md) | 1 |
| [bbugyi200.athena.sase-1bt.11](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1bt.11.md) | [sase-1bt.11](sase-1bt.11.md) | 1 |
| [bbugyi200.athena.sase-1bt.12](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bt.12/README.md) | [sase-1bt.12](sase-1bt.12.md) | 1 |
| [bbugyi200.athena.sase-1bt.13](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bt.13/README.md) | [sase-1bt.13](sase-1bt.13.md) | 1 |
| [bbugyi200.athena.sase-1bt.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bt.2/README.md) | [sase-1bt.2](sase-1bt.2.md) | 1 |
| [bbugyi200.athena.sase-1bt.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1bt.3.md) | [sase-1bt.3](sase-1bt.3.md) | 1 |
| [bbugyi200.athena.sase-1bt.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bt.4/README.md) | [sase-1bt.4](sase-1bt.4.md) | 1 |
| [bbugyi200.athena.sase-1bt.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bt.5/README.md) | [sase-1bt.5](sase-1bt.5.md) | 1 |
| [bbugyi200.athena.sase-1bt.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1bt.6.md) | [sase-1bt.6](sase-1bt.6.md) | 1 |
| [bbugyi200.athena.sase-1bt.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bt.7/README.md) | [sase-1bt.7](sase-1bt.7.md) | 1 |
| [bbugyi200.athena.sase-1bt.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bt.8/README.md) | [sase-1bt.8](sase-1bt.8.md) | 1 |
| [bbugyi200.athena.sase-1bt.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bt.9/README.md) | [sase-1bt.9](sase-1bt.9.md) | 1 |
| [bbugyi200.athena.sase-1bt.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1bt.land.md) | [sase-1bt](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@9368ddf`](https://github.com/sase-org/sase-core/commit/9368ddfc916e44cf2b05d95ca46dcc428a6b9dd0) | feat(tool-run): add live glance, briefs, and node-summary projections | [sase-1bt.1](sase-1bt.1.md) | 2026-09-27 19:26:49 EDT |
| sase-core | [`sase-core@830e900`](https://github.com/sase-org/sase-core/commit/830e9003ea4139a58fc907aae8f301f652e1657e) | feat(tool-run): add tool\_run\_detail projection with stage timeline and witness counts | [sase-1bt.2](sase-1bt.2.md) | 2026-09-27 20:29:47 EDT |
| sase | [`5c54e6c`](https://github.com/sase-org/sase/commit/5c54e6c14b641766c60349dc095ec4a63a092755) | feat(tool-runs): typed adapters, view vocabulary, beta flag, shared log tail, chop glyph move (sase-1bt.3) | [sase-1bt.3](sase-1bt.3.md) | 2026-09-27 22:42:38 EDT |
| sase | [`4f09a28`](https://github.com/sase-org/sase/commit/4f09a28ea1bc6d6a7cd4828ab79a46a8719aea4e) | feat(ace-tui): implement glance row chips for tool runs | [sase-1bt.4](sase-1bt.4.md) | 2026-09-27 23:51:29 EDT |
| sase | [`e771faa`](https://github.com/sase-org/sase/commit/e771faa8535ee039341157c71c6eea8ae6cbf7d3) | feat(tool-runs): add header chip with node selector and summary loader | [sase-1bt.5](sase-1bt.5.md) | 2026-09-28 01:25:29 EDT |
| sase | [`83dc078`](https://github.com/sase-org/sase/commit/83dc078e33c079009c5b78cd2abc54b8455941e8) | feat(ace-tui): give Tools deck two card hosts with Runs first (sase-1bt.6) | [sase-1bt.6](sase-1bt.6.md) | 2026-09-28 03:04:54 EDT |
| sase | [`89e4882`](https://github.com/sase-org/sase/commit/89e48828033154d528684db50a9bc0dfae9487a1) | feat(runs-card): add tool run block anatomy with waterfall, detail, and log hints | [sase-1bt.7](sase-1bt.7.md) | 2026-09-28 04:39:06 EDT |
| sase | [`8c134b8`](https://github.com/sase-org/sase/commit/8c134b8169b6d9a7d7ca371077bf75a1af3812c5) | feat(ace-tui): add Admin Center Tools pane with Runs, Failures, and Catalog views (sase-1bt.10) | [sase-1bt.10](sase-1bt.10.md) | 2026-09-28 05:35:15 EDT |
| sase | [`5b409a5`](https://github.com/sase-org/sase/commit/5b409a5aa373f2b3f6b30a4de9f05acea9325459) | feat(runs-card): live run blocks with in-place progress, silent state, and follow/hold (sase-1bt.8) | [sase-1bt.8](sase-1bt.8.md) | 2026-09-28 05:43:35 EDT |
| sase | [`43cd823`](https://github.com/sase-org/sase/commit/43cd823afe8a54ad319dc944eda8da6cd5de3622) | feat(tool-runs): add run-links joining LLM calls to tool runs | [sase-1bt.9](sase-1bt.9.md) | 2026-09-28 06:14:44 EDT |
| sase | [`c84f74c`](https://github.com/sase-org/sase/commit/c84f74c5f1c96580fc91324de0dd9c2986c59cab) | feat(ace-tui): tool-run actions with confirmed stop, catalog launch, OpenToolRun notify, procs decode, palette (sase-1bt.11) | [sase-1bt.11](sase-1bt.11.md) | 2026-09-28 09:05:18 EDT |
| sase | [`02ff491`](https://github.com/sase-org/sase/commit/02ff49120fe5dae7773f5424e99045fcd9c4e25a) | feat(ace-tui): cut over ToolRun surfaces, retire ace\_tool\_runs (sase-1bt.12) | [sase-1bt.12](sase-1bt.12.md) | 2026-09-28 13:36:04 EDT |
| sase | [`7fc18e6`](https://github.com/sase-org/sase/commit/7fc18e6325c4e60789b0421985fe3d5ed98a6c2d) | docs(tui): document ToolRun surfaces, keys, and Admin Center tab | [sase-1bt.13](sase-1bt.13.md) | 2026-09-28 14:00:46 EDT |
| sase | [`386d383`](https://github.com/sase-org/sase/commit/386d383a942aeeef8f62b83195b4fa2d9619e24d) | feat(ace): wire every ToolRun jump, fix glance rebuilds, land sase-1bt | [sase-1bt](README.md) | 2026-09-28 16:31:57 EDT |
| sase-core | [`sase-core@6557e01`](https://github.com/sase-org/sase-core/commit/6557e0168388e9b0632391e0c36789ec13f6ab3f) | feat(tool-run): failures store and triage stage updates | [sase-1bt](README.md) | 2026-09-28 16:37:58 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:2v--1][1] | confirm sase-1bt is closed before removing its stale symvision epic-symbol entries | 1 |
| read-by | [agent:research.9b.cld][2] | Find the plan section governing the Tool runs expanded header field | 1 |
| read-by | [agent:research.9b.gem][3] | Check original design specification for ToolRun header chip and expanded Tool runs field (plan §3.7) | 1 |
| read-by | [agent:research.q.cdx][4] | Verify current E1-E5 completion, shipped functionality, acceptance evidence, and remaining gaps before valuing E6-E8 | 1 |
| read-by | [agent:research.q.cld][5] | Check prerequisite/status for E6-E8 re-evaluation | 1 |
| read-by | [agent:research.q.grk][6] | Confirm E1-E5 epic status and remaining work before evaluating E6-E8 | 1 |
| read-by | [agent:sase-1bt.4][7] | check epic children status | 1 |
| read-by | [agent:sase-1bt.8][8] | Need epic status for phase ordering | 1 |
| read-by | [agent:sase-1bt.land--2][9] | closeout check | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.2v.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9b.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9b.gem/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.cdx/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.cld/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.grk/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bt.4/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bt.8/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1bt.land.md

<!-- sase:referenced-by:end -->
