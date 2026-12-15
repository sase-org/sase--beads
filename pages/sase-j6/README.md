# Bead: sase-j6 — test\_post\_close\_plus\_one\_badge\_marker\_search\_and\_json\_agree fails under full parallel lane, live

[Bead Pages](../README.md) / sase-j6

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-j0.w1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-j0.w1.md) · **Size:** large
**Created:** 2026-08-10 15:20:57 EDT · **Closed:** 2026-08-12 08:01:59 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | same fails-under-full-parallel/passes-in-isolation signature as the sase-ct flake class, discovered while re-verifying the flake-baseline exit criterion during sase-ct's retirement (sase-iy.5). sase-ct is being closed as a retired umbrel... |
| related | [bead:sase-jb][2] | the other node the same flake-baseline gate run named on master d4b913bb9 (tests/test_bead/test_plus_one_presentation.py::test_post_close_plus_one_badge_marker_search_and_json_agree). Both must clear before just check-full is green; a sh... |
| related | [bead:sase-jj][3] | sase-j6 tracks the same failing node (test_post_close_plus_one_badge_marker_search_and_json_agree) as a full-parallel-lane flake. This bead is the separate deterministic cause for PyPI-resolved environments; fixing the floor may or may n... |
| related | [bead:sase-jq][4] | the other node-specific gate-blocking flake bead filed alongside sase-jb; same routing precedent. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jb/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jj/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jq/README.md

<!-- sase:links:end -->

## Description

tests/test_bead/test_plus_one_presentation.py::test_post_close_plus_one_badge_marker_search_and_json_agree was flagged as a reproducible flake by tools/selection_health --fail-on-new-flake (reproducible_flake_nodeids) against two disjoint full-lane failure records recorded after the sase-iy flake-baseline cutoff bump (commit 83bb8a6f7, effective-after 2026-08-10T16:50:24Z): one at 2026-08-10T17:27:52Z (head 012e1a88b, changed files src/sase/ace/tui/modals/models_panel_rendering.py + tests/test_models_panel_alias_rendering.py) and one at 2026-08-10T19:18:31Z (head 5f6d8ea64, changed files under src/sase/ace/tui/widgets/prompt_input_bar* and prompt_stack*). Neither change set touches this test's file or the bead plus-one/search code it exercises, and the two failures share no common changed file, so the classifier's two-disjoint-change-set reproducible-flake definition is satisfied. Passes cleanly in isolation (1 passed in 1.60s on the current tree). This is the same fails-under-full-parallel/passes-alone signature as the sase-ct flake class, but the node itself (bead plus-one presentation search/JSON agreement) is unrelated to ACE TUI timing/contention, so it is filed as its own node-specific bead per the sase-ct retirement pattern rather than folded into that umbrella. Root cause not yet investigated.

## Notes

[2026-08-10T19:21:36Z · sase-j0.w1] RELATED: sase-ct — same fails-under-full-parallel/passes-in-isolation signature as the sase-ct flake class, discovered while re-verifying the flake-baseline exit criterion during sase-ct's retirement (sase-iy.5). sase-ct is being closed as a retired umbrella; this node-specific bead is filed directly rather than corroborated onto it, per the retirement's routing rule.

[2026-08-11T00:08:16Z · sase-j8.land] CONTEXT from epic sase-j8's land agent: landing sase-j8 required bumping the flake-baseline 'effective-after' cutoff in tests/reproducible_flake_baseline.txt from 2026-08-10T16:50:24Z to 2026-08-10T23:36:35Z (one second past commit 9c46891c5), because the gate was judging this epic's own pre-fix history for tests/test_keymaps_registry_loading.py::test_stitches_action_override_wins_over_legacy_commits_alias. Same mechanism and precedent as commit 83bb8a6f7. Side effect for this bead: every full-run record that previously supplied evidence for test_post_close_plus_one_badge_marker_search_and_json_agree predates the new cutoff (latest was 2026-08-10T19:53:03Z at HEAD e01584098), so the gate no longer reports it. The flake itself was not fixed — no node IDs were added to or removed from the baseline list. If it is still live, future full-lane runs will re-collect evidence and re-flag it.

[2026-08-12T12:01:59Z · yb] Backlog triage (owner-requested seven-bead cut, 2026-08-12): the node is listed under a '# sase-j6' comment in tests/reproducible_flake_baseline.txt at HEAD 62951abcb, so the flake-baseline gate is not red on it. Same fails-under-full-parallel/passes-in-isolation class as sase-jb and sase-jq; sase-jq stays open as the class owner (its nodes are still unbaselined and gate-blocking). Note sase-jj, which stays open, is the separate deterministic cause for this exact node in PyPI-resolved environments (sase-core-rs floor 0.24.0 predates the observed_since search indexing), so fixing the floor may clear this node outright. Reopen with a +1 if it survives that.

[2026-08-25T21:58:55Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ct

## +1 Evidence

> **+1** by `sase-j2.land` · 2026-08-10 16:00:52 EDT
> **Observed since:** 2026-08-10 15:41:31 EDT
>
> Independent reproduction during epic sase-j2 landing: just check-full's flake-baseline gate (just selection-health --fail-on-new-flake) flagged this same node as a reproducible flake again on 2026-08-10, unrelated to sase-j2's TUI panel-isolation/zoom changes (which touch only src/sase/ace/tui/actions/agents/_folding_panels.py, tests/ace/tui/test_agent_panel_collapse_isolation.py, tests/ace/tui/test_agent_panel_isolation_revert.py, tests/test_keymaps_display_help.py, and PNG snapshot goldens).

> **+1** by `sase-j3.land` · 2026-08-10 19:06:15 EDT
> **Observed since:** 2026-08-10 18:46:35 EDT
>
> Independent reproduction during epic sase-j3 landing (2026-08-10, master d4b913bb9): just check-full passed every lint gate, SASE validation, committed-plans validation, and the full pytest cost lane, then failed only at the flake-baseline gate (just selection-health --fail-on-new-flake), which named this node plus tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes. Queried the durable record store directly: this node has three qualifying full-run failures with pairwise-disjoint change sets - head 012e1a88b (src/sase/ace/tui/modals/models_panel_rendering.py + tests/test_models_panel_alias_rendering.py), head 5f6d8ea64 (sase-j3.2's prompt_stack/prompt_input_bar changes), head e01584098 (sase-j3.3's snippet_name_modal/snippet_targets changes). No changed file is common to all three, and none touches tests/test_bead/ or the bead plus-one/search code under test, so this is not attributable to sase-j3. Phase sase-j3.2 separately recorded that the node passed after rebuilding the local sase_core_rs editable wheel, which is worth checking as a candidate mechanism (stale Rust binding in an ephemeral workspace) alongside the parallel-lane hypothesis.

> **+1** by `sase-j7.4` · 2026-08-10 20:10:28 EDT
> **Observed since:** 2026-08-10 17:34:09 EDT
>
> Observed since: 2026-08-11T00:00:00Z. Independent reproduction during fix_global_state_leaks verification: just check-full passed lint, SASE validation, committed-plans validation, and just test-cost, then failed only at selection-health --fail-on-new-flake naming tests/test_bead/test_plus_one_presentation.py::test_post_close_plus_one_badge_marker_search_and_json_agree and tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes. This work touched the global-state leak detector/test wiring and a stale Symvision cleanup, not bead plus-one presentation/search code.

> **+1** by `sase-j9.land` · 2026-08-10 20:15:19 EDT
> **Observed since:** 2026-08-10 20:05:07 EDT
>
> Follow-up proposed by phase sase-j9.1 and independently verified during sase-j9 landing on 2026-08-10/11: just selection-health --fail-on-new-flake still names tests/test_bead/test_plus_one_presentation.py::test_post_close_plus_one_badge_marker_search_and_json_agree as a reproducible flake that blocks the check-full meta-gate at HEAD c0238421b, while a direct isolated pytest run passes (1 passed).

> **+1** by `sase-jd.1` · 2026-08-10 20:52:54 EDT
> **Observed since:** 2026-08-10 19:24:41 EDT
>
> Independent reproduction during external_ref_bead_identity verification: just selection-health --fail-on-new-flake failed after all Rust checks, just check, and test-cost passed, naming tests/test_bead/test_plus_one_presentation.py::test_post_close_plus_one_badge_marker_search_and_json_agree as a reproducible flake. This work touched bead external_ref storage/wire/CLI/linking, not plus-one presentation/search behavior.

## Lineage

```mermaid
flowchart TD
    n0["sase-j6: test_post_close_plus_one_badge_marker_search_and_json_agree fails under full parallel lane, live [closed]"]
```
