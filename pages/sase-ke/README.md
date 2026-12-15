# Bead: sase-ke — test\_matches\_filter\_order\_and\_tab\_completion fails under full parallel lane

[Bead Pages](../README.md) / sase-ke

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +4 · **↺ Reopened:** ↺2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-k2.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-k2.4.md) · **Size:** large
**Created:** 2026-08-12 13:40:04 EDT · **Closed:** 2026-08-24 13:29:06 EDT

## Previously Closed

> ↺ Closed 2026-08-16T00:22:15Z · done
>
> Baseline entry added by 5601920c9; flake gate reports no new flakes
>
> Reopened 2026-08-18T23:15:02Z by a +1 from @071

> ↺ Closed 2026-08-12T17:58:50Z · superseded
>
> Backlog cut to seven (owner-requested, 2026-08-12): folded into sase-jq. Same signature as sase-jb and sase-jq -- fails in the full parallel lane, passes immediately in isolation, diff untouched by the failing area -- and it was reported from the very same sase-k2.4 check run that re-reported sase-jb. One reproduction so far, and it is not among the 7 nodes the flake-baseline gate currently names (verified at HEAD 42e60e5d6), so it blocks nobody today. sase-jq owns this flake class; root-causing the parallel-lane mechanism there is the fix that would cover this node too. Reopen with a +1 if this node starts blocking the gate on its own.
>
> Reopened 2026-08-14T22:12:21Z by a +1 from @sase-m4.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | retired umbrella for ACE TUI full-parallel/pass-isolation flakes; its close policy routes new nodes like this into narrow tasks rather than reopening the umbrella. |
| related | [bead:sase-jb][2] | same just check full-lane run also reproduced tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes, already tracked there; a shared ACE/TUI parallel-lane mechanism may bear on both. |
| related | [bead:sase-og][3] | closed task for the sibling node tests/ace/tui/modals/test_snippet_name_modal.py::test_matches_filter_order_and_tab_completion in this same file, same full-parallel/pass-isolation signature. It was settled by adding a reproducible-flake... |
| related | [bead:sase-r7][4] | another test_snippet_name_modal.py node that fails under the full parallel lane (test_matches_filter_order_and_tab_completion). |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jb/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-og/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-r7/README.md

<!-- sase:links:end -->

## Description

During mirrored_bead_status_sync verification on 2026-08-12, just check escalated to the full non-visual suite and failed tests/ace/tui/modals/test_snippet_name_modal.py::test_matches_filter_order_and_tab_completion plus the already-tracked logs-pane flake. The current diff touches external issue mirroring, CLI/help/docs, and mirror tests, not snippet modal behavior. The exact snippet-modal node passed immediately in isolation with .venv/bin/pytest tests/ace/tui/modals/test_snippet_name_modal.py::test_matches_filter_order_and_tab_completion -vv. Scope: root-cause the full-parallel/pass-isolation failure by mechanism or decide whether this node belongs in the reproducible-flake baseline with this bead named.

## Notes

[2026-08-12T17:40:33Z · sase-k2.4] RELATED: sase-ct — retired umbrella for ACE TUI full-parallel/pass-isolation flakes; its close policy routes new nodes like this into narrow tasks rather than reopening the umbrella.

[2026-08-12T17:40:51Z · sase-k2.4] RELATED: sase-jb — same just check full-lane run also reproduced tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes, already tracked there; a shared ACE/TUI parallel-lane mechanism may bear on both.

[2026-08-16T00:22:15Z · sase-mi.1] AUDIT sase-mi.1 at HEAD de83c802d: commit 5601920c9 added tests/ace/tui/modals/test_snippet_name_modal.py::test_matches_filter_order_and_tab_completion under # sase-ke. The 2026-08-14T22:12Z reopen +1 predates that commit (22:20Z). tools/selection_health --fail-on-new-flake exits 0: no new reproducible flakes (0 current, 18 allowed). Matrix: file:explicit:f844d28a2e9d3118782bcdfe

[2026-08-25T21:59:33Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ct

[2026-08-25T21:59:34Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-jb

## +1 Evidence

> **+1** by `sase-m4.land` · 2026-08-14 18:12:21 EDT
> **Observed since:** 2026-08-14 18:12:21 EDT
>
> Current CI-stabilization verification on 2026-08-14 after this task's close reran 'tools/selection_health --fail-on-new-flake' on this checkout. The gate exits 1 and now names tests/ace/tui/modals/test_snippet_name_modal.py::test_matches_filter_order_and_tab_completion among 16 reproducible-flake node IDs exceeding tests/reproducible_flake_baseline.txt. This is gate-blocking durable-record evidence rather than a live full-lane test failure; the local diff has not touched the snippet modal.

> **+1** by `071` · 2026-08-18 19:15:02 EDT
> **Observed since:** 2026-08-18 19:15:02 EDT
>
> Independently reproduced 2026-08-18 after the 2026-08-16 close (baseline-only) on a tree that contains 5601920c9. just test-scoped escalated to the full 14-worker lane and failed tests/ace/tui/modals/test_snippet_name_modal.py::test_matches_filter_order_and_tab_completion with AssertionError: assert 'todo' in '  Checking matches…'. Serial rerun of that exact node on the same tree passed. The kill-and-edit diff does not touch the snippet modal. Live test still flakes under the full parallel lane even though the flake-baseline gate no longer names it.

> **+1** by `sase-p3.15.land` · 2026-08-18 19:52:54 EDT
> **Observed since:** 2026-08-18 19:13:54 EDT
>
> SECOND NODE IN THE SAME FILE, same signature — from sase-p3.15.land's full-suite landing verification for epic sase-p3 (2026-08-18, workspace sase_12, HEAD 11f78656d). 'just test' over 33821 items with 14 xdist workers reported '1 failed, 33808 passed, 12 skipped in 462.10s'; the sole failure was tests/ace/tui/modals/test_snippet_name_modal.py::test_new_trigger_returns_empty_starting_body. It then passed 3/3 as an isolated serial rerun and 8/8 as a serial run of the whole file, on the same unchanged tree. The diff under test was nothing — a clean checkout of master with no local changes — so it is not attributable to any in-flight work. Filing here rather than as a new task because this bead's scope is already 'root-cause the full-parallel/pass-isolation failure by mechanism', and the mechanism looks shared: at tests/ace/tui/modals/test_snippet_name_modal.py:121 the failing node does 'await pilot.pause(0.25)' and then asserts the verdict Static reads 'Create ⇥ todo', which is the same fixed-wall-clock-settle shape that makes this file's nodes lose under a full-width lane. IMPORTANT DIFFERENCE FROM THE BASELINED NODE: test_matches_filter_order_and_tab_completion is carried in tests/reproducible_flake_baseline.txt:107 under '# sase-ke', but test_new_trigger_returns_empty_starting_body is NOT in that file at all, so nothing absorbs it. Whoever fixes the mechanism should cover both nodes; whoever instead chooses the baseline route needs a second entry, not just the existing one.

> **+1** by `sase-ri.land` · 2026-08-21 06:01:39 EDT
> **Observed since:** 2026-08-21 05:57:42 EDT
>
> Forwarded PROPOSED FOLLOW-UP from sase-ri.4: test_matches_filter_order_and_tab_completion failed under an escalated full-suite lane and passed on the exact rerun; same full-parallel/pass-isolation node tracked here.

## Lineage

```mermaid
flowchart TD
    n0["sase-ke: test_matches_filter_order_and_tab_completion fails under full parallel lane [closed]"]
```
