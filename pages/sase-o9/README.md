# Bead: sase-o9 — First-class sase monitors on the Admin Center Procs tab

[Bead Pages](../README.md) / sase-o9

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.04g](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.04g.md) · **Assignee:** `sase-o9.land`
**Created:** 2026-08-17 06:54:26 EDT · **Closed:** 2026-08-17 11:02:35 EDT
**Plan:** [202608/procs\_tab\_monitor\_support.md](https://github.com/sase-org/sase--plans/blob/main/202608/procs_tab_monitor_support.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/procs_tab_monitor_support.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-of][2] | the epic whose sase-o9.4 phase added the conditional '⏎: agent' token measured above, and whose sase-o9.5 phase proposed this follow-up after capturing it in config_center_procs_tab_monitors_90x40.png. Its three Procs PNG goldens are the... |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/procs_tab_monitor_support.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-of/README.md

<!-- sase:links:end -->

## Description

A monitor proc is unmistakable on the Procs tab: it wears the orange monitor gear, streams its live output like the agent metadata panel does, names the sase agent it belongs to, and opens that agent on the Agents tab with <enter> — while the tab header reports running plain procs and running monitors as blue and orange gear counts.

## Notes

[2026-08-17T12:20:27Z · 04j--1] DISCOVERED ISSUE: Justfile _lint-symvision still carries --epic-symbol "sase-o9.2(monitor_row_agent_name)" after phase sase-o9.2 closed. Symvision rejects it ('bead sase-o9.2 is closed. Remove this stale --epic-symbol entry and clean up the symbol.'), so just check / just check-full fail for every agent until the entry is removed and monitor_row_agent_name is wired, privatized, or pragma'd per sase/memory/symvision.md. Reproduced 2026-08-17 on the unrelated grouping_cycle_back_to_o tree (monitor e3kcc1p2je2q); this tree does not touch Justfile or that symbol. Same recurring leftover tracked by ready task sase-o7. Recommend the sase-o9 land agent retire the entry and resolve the symbol as part of landing.

[2026-08-17T15:02:35Z · sase-o9.land--2] Verified all five phases against the source and against the epic's five commits (cc805197b o9.1, 6bd5d5722 o9.3, 7202e847b o9.2, 790cb61ee o9.4, 26fefdab7 o9.5), not just against their close notes. o9.1: ObservedProc carries log_path/shell_name from the durable Proc row and _read_log_tail forwards log_path, so an artifacts-owned monitor log streams while store-owned rows still read the store path. o9.2: canonical orange gear in task_row_label() and output_header(); _resolve_monitor_agent_names() builds proc_id -> presented name once per _rebuild_list() (loaded Agent by monitor_id -> shell_name through one identity snapshot -> no name); durable tails routed through the shared cached ANSI renderer with a dim-italic tail-cap notice. o9.3: proc_gear_chips.gear_chip() extracted and reused by ProcIndicator/MonitorIndicator (still hide-at-zero) and by _title_text() for scope-filtered blue/orange counts with the dim zero variant. o9.4: ProcsPaneAgentJumpMixin resolves monitor_id -> Agent, closes the Admin Center and reveals the agent after call_after_refresh, notifies once on no match, is inert in jump mode and on plain rows; subject kwarg threaded through _reveal_agent_row/_notify_member_reveal_failure with Member preserved as default; conditional enter hint and the help-modal Enter row. o9.5: docs/ace.md Monitors subsection, header-count and gear rows, corrected tab key 3 and the 0.25s tick, three PNG goldens.

Every child note addressed: the epic's own note about the stale --epic-symbol sase-o9.2(monitor_row_agent_name) entry is resolved - 7202e847b removed it when monitor_row_agent_name gained a real consumer. Confirmed at close time that the Justfile carries no --epic-symbol entry keyed to sase-o9 or any descendant (only sase-n4*, sase-n4.5 and sase-oc.8 entries remain, all owned by other active epics), and just symvision reports "All public/private classes/functions are used properly!" both before and after this close.

INTEGRATION: reviewed every non-epic commit landed since the epic started. First the ten interleaved ones (ded7f1a5f, 92934cb04, 5be026864, 577986af5, b25f10a72, 442d8711d, 68aaa6863, aaa61b7a5, b8d26eb03, 15c6f8912): none touch this epic's source files, none duplicate proc_gear_chips or the agent-jump path, and the o/O, E and . keymap changes do not collide with the pane's new enter binding, which is modal-local and not keymap-configured. Then, because master had moved 6 commits past the epic's last commit, the tree was fast-forwarded from 26fefdab7 to c715bacbc and re-reviewed: eefc44983 (nest each family monitor under the agent that started it) is the only new commit in this epic's area - it renests monitor rows in the Agents tree but adds no monitor_id -> Agent resolver that the Procs pane should reuse, and the epic's jump correctly delegates to the shared reveal-through-folds machinery (_reveal_agent_row -> prepare/reveal_agent_navigation_target), so the two compose; verified by running the epic's Procs suites together with the new agent-tree, monitor-family and agent-list monitor-row suites, 112 passed. fa1948437 (bead close refuses while leftover --epic-symbol entries remain) applies cleanly because sase-o9 leaves none. 5abf9eb64 and 48856bc89 edit docs/ace.md and the Justfile, the only two files shared with this epic, but in unrelated sections (placeholder ranking; a new sync-completion-spec recipe) with no conflict, and they also removed the sase-o8.4(PlaceholderRankingMetadata) entry that had been holding symvision red repo-wide, so that blocker is gone and task sase-o7 is closed. c715bacbc and 0fa04a7cb are test splits.

VERIFICATION on the fast-forwarded tree (monitor 7r3cvqgwvqtw, HEAD c715bacbc): the whole check-full gate lineup run unchained so each gate reported its own exit. GREEN: fmt-py-check, fmt-md-check, keep-sorted, ruff, mypy, flags, pyscripts, test-waits, changelog, patch/stitch terminology, symvision, toobig, SASE validation and committed-plan validation (combined exit 0), plus test-visual (700 passed, 1 skipped). NOT GREEN, both proven not caused by this epic: (1) test-cost reported 2 failed / 32085 passed / 11 skipped, and both failures are tests/completion/test_snapshot.py (test_checked_in_snapshot_has_no_drift, test_current_structural_view_matches_checked_in_snapshot). I diffed current_structural_view() against the committed tests/completion/snapshots/cli_spec.json: the entire drift is the missing .root.subcommands[bead].subcommands[epic-symbols] node plus the reordering its insertion causes. git log -S proves fa1948437 is the only commit introducing that subcommand, and 48856bc89 (phase sase-oc.1) is the only commit in cli_spec.json's history, so sase-oc.1 checked in a snapshot generated one commit before fa1948437 landed. This epic's five commits touch no argparse parser and nothing under src/sase/completion/, so sase-o9 cannot be the cause; recorded as a DISCOVERED ISSUE on in-progress epic sase-oc with the reproduction, the root cause, and the `just sync-completion-spec` fix, after /sase_new_task's search over every task status and the --since 1w sweep found no semantic duplicate. (2) selection-health --fail-on-new-flake named exactly the two expected pre-existing nodes, tests/fakey/test_usage_limit_e2e.py::test_usage_limit_failure_disables_only_fakey_and_preserves_error and tests/test_models_panel_edit_outcomes.py::test_on_alias_edited_offers_commit_when_in_repo, already carrying this epic's +1 evidence on sase-ob and sase-oh.

FOLLOW-UPS: filed sase-od (Admin Center tab-number docs drift), sase-oe (test_comprehensive_confirmation_stays_open_when_submit_collides xdist flake, routed as a narrow task because sase-ct is a retired umbrella), sase-of (Procs hints line overflow, which the epic's conditional token widens by 10 columns on top of a pre-existing 120-column clip), and sase-ol (test_axe_constrained_width_no_wrap_png_snapshot snapshots the AXE detail pane before its status block renders; it was the sole test-visual failure in the earlier gate run, proven pre-existing by reproducing the byte-identical 23145/586500-pixel signature at 92934cb04, and it passed in this run's test-visual lane, which confirms the intermittent-under-contention diagnosis). Corroborated sase-ob and sase-oh with +1 evidence for the two nodes holding selection-health red, both with failure records from pre-epic heads, and corroborated sase-o7 (now closed) with a +1 for the stale sase-o8.4(PlaceholderRankingMetadata) entry that had been holding symvision red repo-wide. Recorded the completion-spec drift on epic sase-oc as described above. Declined to create anything for tests/test_config_cache.py::test_selector_change_eventually_invalidates_merged_config: c715bacbc split that file, so the gate now excludes the nodeid as no-longer-collectable, and task sase-mv already owns that area.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-o9.1](sase-o9.1.md) | Observer carries the monitor's log path and agent name | ✓ closed | small | 2026-08-17 | 1 | 1 |
| [sase-o9.2](sase-o9.2.md) | Monitor rows wear the gear and name their agent | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-o9.3](sase-o9.3.md) | Blue and orange gear counts in the tab header | ✓ closed | small | 2026-08-17 | 1 | 1 |
| [sase-o9.4](sase-o9.4.md) | \<enter\> opens the monitor's agent on the Agents tab | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-o9.5](sase-o9.5.md) | Documentation and visual snapshot suite | ✓ closed | small | 2026-08-17 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-o9: First-class sase monitors on the Admin Center Procs tab [closed]"]
    n1["sase-o9.1: Observer carries the monitor's log path and agent name [closed]"]
    n2["sase-o9.2: Monitor rows wear the gear and name their agent [closed]"]
    n3["sase-o9.3: Blue and orange gear counts in the tab header [closed]"]
    n4["sase-o9.4: &lt;enter&gt; opens the monitor's agent on the Agents tab [closed]"]
    n5["sase-o9.5: Documentation and visual snapshot suite [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-o9.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-o9.1/README.md) | [sase-o9.1](sase-o9.1.md) | 1 |
| [bbugyi200.athena.sase-o9.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-o9.2/README.md) | [sase-o9.2](sase-o9.2.md) | 1 |
| [bbugyi200.athena.sase-o9.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-o9.3/README.md) | [sase-o9.3](sase-o9.3.md) | 1 |
| [bbugyi200.athena.sase-o9.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-o9.4/README.md) | [sase-o9.4](sase-o9.4.md) | 1 |
| [bbugyi200.athena.sase-o9.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-o9.5/README.md) | [sase-o9.5](sase-o9.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cc80519`](https://github.com/sase-org/sase/commit/cc805197bc0314307190fcc1cf22725d0856f907) | feat(ace-tui): stream monitor proc tails from their own log path | [sase-o9.1](sase-o9.1.md) | 2026-08-17 07:17:43 EDT |
| sase | [`6bd5d57`](https://github.com/sase-org/sase/commit/6bd5d57229493bb2db0d1d6b762ff7acc153d3a3) | feat(ace-tui): split blue/orange gear counts into the procs pane header | [sase-o9.3](sase-o9.3.md) | 2026-08-17 07:40:37 EDT |
| sase | [`7202e84`](https://github.com/sase-org/sase/commit/7202e847bfc8ab5cd44260e8b71955052580f26a) | feat(ace-tui): mark monitor rows with a gear and their agent's name | [sase-o9.2](sase-o9.2.md) | 2026-08-17 08:03:53 EDT |
| sase | [`790cb61`](https://github.com/sase-org/sase/commit/790cb61ee128b097842616881b92dfa3f91cf46c) | feat(ace-tui): jump from a Procs pane monitor row to its agent with Enter | [sase-o9.4](sase-o9.4.md) | 2026-08-17 08:36:36 EDT |
| sase | [`26fefda`](https://github.com/sase-org/sase/commit/26fefdab753e6a0bfbed1dcb2aacec935e3d12da) | docs(ace): document Procs monitors and add visual goldens | [sase-o9.5](sase-o9.5.md) | 2026-08-17 09:01:30 EDT |
