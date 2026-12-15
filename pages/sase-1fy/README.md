# Bead: sase-1fy — test\_prompt\_tab\_focus\_steal fails under xdist with FrontmatterPanel.on\_mount NoMatches

[Bead Pages](../README.md) / sase-1fy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +6
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1fu.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1fu.land.md) · **Size:** large
**Created:** 2026-10-04 09:29:15 EDT · **Closed:** 2026-10-26 13:59:01 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1fu.1][1] | Same file passed alone during phase sase-1fu.1, which is the serial half of the flake evidence |
| related | [bead:sase-1fu.4][2] | Proposing phase: note #1 recorded the five xdist failures and the FrontmatterPanel.on_mount teardown errors |
| related | [bead:sase-1g5][3] | Same FrontmatterPanel.on_mount NoMatches('#frontmatter-raw') under xdist; different pytest node so this stays node-specific |
| related | [bead:sase-1g8][4] | Same prompt-bar xdist lane; that node is FrontmatterPanel NoMatches, this one is next-word peek visibility |
| related | [bead:sase-1gg][5] | Same FrontmatterPanel.on_mount NoMatches('#frontmatter-raw') class; different pytest node, so this stays node-specific |
| related | [bead:sase-j7][6] | Open flake-class epic for parallel-lane failures; this node is not named there and is not confirmed to be process-global state |
| related | [bead:sase-pe][7] | Closed node-specific bead for a different test that failed with NoMatches on #frontmatter-raw; do not treat that close as covering this node |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1fu/sase-1fu.1.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1fu/sase-1fu.4.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1g5/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1g8/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1gg/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[7]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pe/README.md

<!-- sase:links:end -->

## Description

Phase sase-1fu.1 note #1 (2026-10-03): the guarded check's scoped suite failed tests/ace/tui/widgets/test_prompt_tab_focus_steal.py, and the same file passed alone (5 passed). Phase sase-1fu.4 note #1 (2026-10-04): guarded check a02d6119e8519df3ad9af681b421ea69 had 6,348 passed, 5 failed, and 5 errors, all five cases in that file, each with a FrontmatterPanel.on_mount NoMatches(#frontmatter-raw) teardown error. The same 5 failed / 5 errors reproduced with `pytest -n 4 --dist=worksteal -q tests/ace/tui/widgets/test_prompt_tab_focus_steal.py` on commit 2307212bcd (18.95s). sase-1fu did not edit frontmatter_panel.py. This land agent did not re-run the file. The serial pass and the xdist failure are the two phase notes, so this is a flake rather than a streaming defect. Closed task sase-pe fixed a different node (test_enter_loads_raw_definition_and_binds_source) with the same missing-widget symptom. Open epic sase-j7 tracks the parallel-lane flake class but does not name this node.

---

\## Flake report

- **Test:** `tests/ace/tui/widgets/test_prompt_tab_focus_steal.py::test_tab_after_background_refresh_stays_on_agents[refresh_display-insert]`
- **Repro:** `pytest -n 4 --dist=worksteal -q tests/ace/tui/widgets/test_prompt_tab_focus_steal.py`

Phase sase-1fu.1 note #1 (2026-10-03): the guarded check's scoped suite failed tests/ace/tui/widgets/test_prompt_tab_focus_steal.py, and the same file passed alone (5 passed). Phase sase-1fu.4 note #1 (2026-10-04): guarded check a02d6119e8519df3ad9af681b421ea69 had 6,348 passed, 5 failed, and 5 errors, all five cases in that file, each with a FrontmatterPanel.on_mount NoMatches(#frontmatter-raw) teardown error. The same 5 failed / 5 errors reproduced with `pytest -n 4 --dist=worksteal -q tests/ace/tui/widgets/test_prompt_tab_focus_steal.py` on commit 2307212bcd (18.95s). sase-1fu did not edit frontmatter_panel.py. This land agent did not re-run the file. The serial pass and the xdist failure are the two phase notes, so this is a flake rather than a streaming defect. Closed task sase-pe fixed a different node (test_enter_loads_raw_definition_and_binds_source) with the same missing-widget symptom. Open epic sase-j7 tracks the parallel-lane flake class but does not name this node.

## Notes

[2026-10-26T17:59:01Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 69b492c278 (10-05, FrontmatterPanel.on_mount tolerates childless mount) plus 3569571a73 (AcePage pump-task drain); the bead's deterministic serial repro (test_macro_browser_load_keymap.py + test_prompt_tab_focus_steal.py, 3/3 failing on 10-05) now passes 19/19; 47 local failures through 10-05 17:20Z, none since.

## +1 Evidence

> **+1** by `0vz.f0--2` · 2026-10-04 09:40:26 EDT
> **Observed since:** 2026-10-04 09:34:11 EDT
>
> Independent reproduction on 2026-10-04 in sase_13 during restart-callback verification. SASE_PYTEST_WORKERS=4 sase tool run test -- tests/ace/tui/widgets/test_prompt_tab_focus_steal.py (with update_run_actions, plugins_browser_pane_sase_update, proc_actions_session_workers_overlay) failed 2 / errored 2 on test_tab_after_background_refresh_stays_on_agents[refresh_display-*]: wait_for 5s timeout mounting the home prompt, FrontmatterPanel.on_mount NoMatches('#frontmatter-raw'), AcePageGroup isolation leak (focus expected AgentList/agent-list-panel, got None). Tool run f0f1c66bf2ef04c14a3889d1783c9855 triaged KNOWN with possible owner sase-1fy. This tree does not edit frontmatter_panel.py or the prompt-tab test.

> **+1** by `0wb` · 2026-10-04 10:50:25 EDT
> **Observed since:** 2026-10-04 09:09:15 EDT
>
> Independent full-check reproduction in ToolRun c1e5f1b6aa25ee4082eed4ffd49b770d: five nodes in tests/ace/tui/widgets/test_prompt_tab_focus_steal.py failed with FrontmatterPanel missing-widget, refresh timeout, and duplicate widget ID teardown errors. The same-tree focused rerun ToolRun 6993fbd2beea4439ad582f0e7e0cdbaf passed the selected prompt-tab test. The implementation does not touch this TUI file; full parallel lane failure with focused pass.

> **+1** by `sase-1eq.5.1.land` · 2026-10-04 22:52:26 EDT
> **Observed since:** 2026-10-04 22:15:14 EDT
>
> Independent serial (non-xdist) reproduction at master 404b0e2ac2 by the sase-1eq.5.1 land agent: '.venv/bin/python -m pytest -q -p no:cacheprovider tests/ace/tui/test_macro_browser_load_keymap.py tests/ace/tui/widgets/test_prompt_tab_focus_steal.py' failed 3 of 3 runs (full run: 5 failed + 5 errors). The first failure, test_tab_after_background_refresh_stays_on_agents[refresh_display-insert], hits the wait_for 5s timeout with FrontmatterPanel.on_mount (frontmatter_panel.py:206) NoMatches('#frontmatter-raw') on FrontmatterPanel(id='frontmatter-panel', classes='hidden'), then DuplicateIds / AcePageGroup isolation-leak teardown errors. test_prompt_tab_focus_steal.py alone passed (5 passed, 12.5s). The trigger is order-dependent state left by the preceding macro-browser keymap file, not xdist itself: this two-file serial command is a deterministic repro for the fixer. Phases sase-1eq.5.1.3 (notes #1, #3) and sase-1eq.5.1.6 (note #2) recorded the same stack on tests/ace/tui/test_app_title.py::test_on_mount_refines_title_to_resolved_version and tests/ace/tui/test_artifacts_limit_keys.py::test_agents_tab_ctrl_j_does_not_rewrite_artifacts_query (both pass in isolation), so check a FrontmatterPanel.on_mount fix against those nodes too. sase-1eq.5.1 did not cause this: its tui-contracts phase saw the suite fail on a clean base before any epic commit.

> **+1** by `sase-1gt.4--1` · 2026-10-05 13:26:52 EDT
> **Observed since:** 2026-10-05 13:22:52 EDT
>
> Independent repro from sase-1gt.4 check run 4378e799592632616eb699362f69373d (just check, 2026-10-05): all 5 nodes in tests/ace/tui/widgets/test_prompt_tab_focus_steal.py failed with 5 teardown errors in the full suite. Reproduced on clean base tree (changes stashed): serial run of the file alone gives the same 5 failed + 5 errors. Solo single-node run shows flake variance: wait_for() 5s timeout / AcePageGroup isolation leak instead of the NoMatches signature. File untouched by sase-1gt.4.

> **+1** by `sase-1gt.land` · 2026-10-05 13:43:41 EDT
> **Observed since:** 2026-10-05 13:33:52 EDT
>
> Relayed proposing phase sase-1gt.3 note #2: the five prompt-tab focus tests fail with five teardown errors (NoMatches, DuplicateIds launch-context-source, focus-isolation leak) identically on its clean base tree. Phase sase-1gt.4 note #1 and its existing +1 add solo serial failures and wait_for/AcePageGroup leak variance; those failures predate its changes. Distinct from the childless FrontmatterPanel mount regression fixed by sase-1gt.2, and already owned by this task; no duplicate task.

> **+1** by `sase-1g4.land` · 2026-10-05 20:19:12 EDT
> **Observed since:** 2026-10-05 19:59:23 EDT
>
> Relayed by sase-1g4.land from sase-1g4.3 note #1 and sase-1g4.4 note #7 (2026-10-05): test_prompt_tab_focus_steal.py failed under the full parallel lane in both phases (sase-1g4.4: 5 failed + 5 errors; sase-1g4.3: test_tab_after_background_refresh_stays_on_agents with a DuplicateIds/isolation-leak cascade), and the file passed serially on the same trees (4-5 passed). Neither phase edited focus or deck code.

## Lineage

```mermaid
flowchart TD
    n0["sase-1fy: test_prompt_tab_focus_steal fails under xdist with FrontmatterPanel.on_mount NoMatches [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3y.cdx][1] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][2] | Audit of task beads +1ed in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.final][3] | Lead researcher verifying fixed-or-live disagreements for 48h task bead impact audit | 1 |
| read-by | [agent:research.3y.grk][4] | Audit task beads +1ed in last 48h for impact ranking | 1 |
| read-by | [agent:sase-1eq.5.1.6--3][5] | Check existing xdist FrontmatterPanel NoMatches task against the check failure | 1 |
| read-by | [agent:sase-1eq.5.1.land][6] | Decide whether FrontmatterPanel NoMatches follow-ups from sase-1eq.5.1 phases duplicate these flake tasks | 1 |
| read-by | [agent:sase-1gt.4--1][7] | Checking whether this task bead tracks the focus_steal check failure | 1 |
| read-by | [agent:sase-1gt.land][8] | Need existing focus-isolation report and child proposal corroboration | 1 |
| read-by | [agent:sase-1ou.1][9] | find fix commit for fixed-at | 1 |
| read-by | [agent:toobig-am.archive_controller_build.0][10] | Need to check whether an existing active TUI test-flake effort causally owns the Archive focus failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eq.5.1.6.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eq.5.1.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1gt.4.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1gt.land/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-am.archive_controller_build.0/README.md

<!-- sase:referenced-by:end -->
