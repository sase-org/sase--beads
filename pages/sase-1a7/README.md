# Bead: sase-1a7 — test\_files\_ctrl\_j\_scrolls\_page\_anchor\_to\_top times out under full-lane load, passes focused

[Bead Pages](../README.md) / sase-1a7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +9 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0sp--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0sp.md) · **Size:** large
**Created:** 2026-09-25 21:31:26 EDT · **Closed:** 2026-10-30 03:56:51 EDT

## Previously Closed

> ↺ Closed 2026-10-19T12:39:11Z · done
>
> The phase directly repaired the issue and its stress checks plus release gates passed.
>
> Reopened 2026-10-23T22:20:19Z by a +1 from @sase-1n6.5.1.5.2.1.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1br][1] | Sibling deck pilot flaking in isolation on the same scroll-settle wait_for timeout; likely shared settle-wait root cause |
| related | [bead:sase-1qd][2] | Earlier Files-deck wait timeout under full-lane load on a different node |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1br/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1qd/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/widgets/decks/test_deck_spread_pilot.py::test_files_ctrl_j_scrolls_page_anchor_to_top`
- **Repro:** `.venv/bin/python -m pytest tests/ace/tui/widgets/decks/test_deck_spread_pilot.py::test_files_ctrl_j_scrolls_page_anchor_to_top -q -p no:randomly`

Failed once in the full 3-worker `just check` lane (`wait_for(...) timed out after
5.0s`) while the host sat at load1 30-45 over a 32-minute suite run, then passed
on the same tree in a focused rerun (part of a 21-passed focused batch in
~24s). Classic load-timing flake; no code overlap with the
monitor_failed_count_leak diff under verification.

Observed at HEAD `eba6b80d0` during monitored `just check` run `5gky1hb2f6rp`
(tool run `f612c7e28035a677677bc1779111476b`).

---

\## Flake report

- **Test:** `tests/ace/tui/widgets/decks/test_deck_spread_pilot.py::test_files_ctrl_j_scrolls_page_anchor_to_top`
- **Repro:** `.venv/bin/python -m pytest tests/ace/tui/widgets/decks/test_deck_spread_pilot.py::test_files_ctrl_j_scrolls_page_anchor_to_top -q -p no:randomly`

Fail rate 1/2 observed: failed once in the full 3-worker lane at load1 30-45 (5.0s wait_for timeout), passed once focused on the identical tree (~24s batch). Serial focused rerun passes; parallel full-lane run fails.

## Notes

[2026-10-08T15:12:21Z · sase-1i5.7] Phase sase-1i5.7 (deck-scroll-settle) converted your final wait to the shared wait_for_anchor_scroll helper (tests/ace/tui/widgets/decks/_deck_settle.py) alongside the sase-1br fix, but could NOT verify it here: the node fails at setup with the pre-existing content-layout wire schema-5 RuntimeError (src/sase/core/content_layout_wire.py:227), reproducing identically on the clean tree - recorded as PROPOSED FOLLOW-UP on sase-1i5.7. Leaving you open for the land agent / owner to verify once that env issue is fixed; the shared helper already covers your wait.

[2026-10-19T12:39:11Z · sase-1mk.9.7.land] Fixed by phase sase-1mk.3 with 20 targeted stress runs and six file-copy checks; release Full CI 39229885153 and Master Gate 39237716543 passed. Evidence: file:explicit:588c932adae1aadce88ef449.

[2026-10-29T15:04:56Z · sase-1ou.6.land--1] CI RECURRENCE (2026-10-29): scheduled Full CI 40879308061 at b10abafcf07450a22334253569725ea2a2251396 contains fix aaa88b002679ac9b12a5cdc4244426daa469011a (git merge-base --is-ancestor exit 0), but Python 3.12 job 123474405005 fails tests/ace/tui/widgets/decks/test_files_anchor_ownership.py::test_visible_paged_restore_still_moves_viewport at its first post-cycle_card(1) wait, line 130. Exact diagnostic: anchor_wait: scroll_y=0 live_target=6 files_nav: scroll_y=0 max_scroll_y=0 pending=1 retry=8 generation=2 confirmed=False textual=8.2.8. Timeout remains 5.0s. URL: https://github.com/sase-org/sase/actions/runs/40879308061/job/123474405005 . The other candidate, scheduled 40825968742 at dd59c28f44c7e5fc83cc75188ca58b710d4f32f7, also contains the fix and lists no watched failure, but individual watched-node execution was not established and is not counted as passing proof. ci_proof_runs=two is NOT satisfied. This is existing epic/task work, not a new follow-up. Reopened sase-1ou.6.1 per the approved plan recurrence branch; sase-1a7 and sase-1ou.6 stay open. Need investigate why enabling trailing reserve leaves max_scroll_y=0, not merely wait for a virtual_size change that never arrives. Preserve assertions, 5s timeout, generation ownership, hidden-paged guard, and manual-scroll behavior; no baseline suppression. The previous loaded-loop max_scroll_y=0 failures are now reproduced in the required CI environment and cannot be dismissed as unrelated.

[2026-10-29T15:05:53Z · sase-1ou.6.land--1] Durable CI failure evidence: file:explicit:c6f1c46fbe473d24b4235abb (candidate SHA ancestry, all Python job summaries, exact watched-node traceback and diagnostic). Use sase artifact read to consume it. The failure is in the first spread navigation wait before the visible-paged restore itself, so investigate trailing-reserve/extent publication rather than treating the test name as evidence of a paged restore defect. Source starting points: decks/_panel_spread_files_scroll.py::_cycle_files_spread and _on_files_scroll_extent; prompt_panel/_section_view.py::enable_section_layout_reserve and get_content_height; files_spread.py::_publish_section_layout. No production or tracked test files changed in this continuation.

[2026-10-30T07:56:51Z · sase-1ou.6.land--3] Verified repair commits 691ef46153, aaa88b0026 and 2e68053dab in live Files scroll/SectionView code. Phase stress evidence: new reserve regression plus watched nodes 50/50 in Python3.14/Textual8.0.1 and Python3.12/Textual8.2.8; loaded decks 5/5 in both. Required two fresh scheduled Full CI runs contain final repair: 40976564464 at f94ad24a4a and 41011050293 at 20dc76bd09. All Python3.12/3.13/3.14 jobs installed Textual8.0.1. Execution reconstructed from exact-source whole-suite selection, no skip/exclusion path for the seven watched tests, complete outcome accounting matching each xdist collection (58928 and59048), and Python3.14 measured file timings; every watched node including trailing_reserve_remeasures has no failure/error. Raw facts and explicit proof method: file:explicit:111a68057073e254863c3f53 (authoritative corrected seven-test inventory). This does not claim individual pass IDs exist in aggregate artifacts. Unrelated CI reds are independently tracked; no assertions, 5s timeout or baseline weakened.

## +1 Evidence

> **+1** by `sase-19x.land` · 2026-09-26 14:29:30 EDT
> **Observed since:** 2026-09-26 14:14:08 EDT
>
> Proposed independently by sase-19x.4 notes #2-3 and sase-19x.9 note #5: test_files_ctrl_j_scrolls_page_anchor_to_top timed out under loaded parallel widgets/check runs, then passed focused on unchanged tree; same node and load sensitivity.

> **+1** by `sase-1b1.land` · 2026-09-27 14:43:36 EDT
> **Observed since:** 2026-09-27 13:35:12 EDT
>
> sase-1b1 land agent, master 372ecc97c3: looping the whole tests/ace/tui/widgets/decks/ dir at -n 6 failed this node on attempt 7 of 7 (wait_for(_files_scroll_on_separator_anchor) timed out after 5.0s at test_deck_spread_pilot.py:156). The same loop on a pre-sase-1b1 worktree (9c4d104aff~1) failed it on attempt 8 of 12. Focused and whole-file runs (serial and -n 4) passed 5/5. So it is load-timing only and predates the deck-views epic; it also showed up in 2 of about 10 small parallel batches.

> **+1** by `sase-1b2.land` · 2026-09-27 18:27:30 EDT
> **Observed since:** 2026-09-27 17:18:33 EDT
>
> Corroboration from epic sase-1b2 phases: sase-1b2.11 note #2 saw tests/ace/tui/widgets/decks/test_deck_spread_pilot.py::test_files_ctrl_j_scrolls_page_anchor_to_top fail in about 1 of 4 ISOLATED runs (5s scroll-settle wait_for timeout) on the clean base tree, and sase-1b2.16 note #1 saw it again. So it is not only a full-lane-load flake. Recorded by sase-1b2.land.

> **+1** by `sase-1bt.land` · 2026-09-28 14:28:22 EDT
> **Observed since:** 2026-09-28 14:07:47 EDT
>
> Independent sighting proposed by sase-1bt.6 (PROPOSED FOLLOW-UP #1, 2026-09-28 02:27 EDT): test_files_ctrl_j_scrolls_page_anchor_to_top failed once under a loaded multi-file run during the tools-deck-cards phase and passed on an isolated rerun on the same tree. Relayed by sase-1bt.land; focused rerun on master 916156f887 passes (1 passed in 2.0s).

> **+1** by `sase-1lh.7.5.4.land` · 2026-10-17 00:16:53 EDT
> **Observed since:** 2026-10-17 00:06:42 EDT
>
> Landing sase-1lh.7.5.4 observed Full CI 38996026102 at 3e950ebdbd fail only this node in Python 3.12: wait_for_anchor_scroll settled_on_live_target timed out after 5s. Python 3.13/3.14 and the visual lane passed. Exact node passes locally at 28ced2a125, 1 passed/2.45s, with no change to its test or shared settle helper since the CI SHA. Existing task remains unresolved; this is environment-different corroboration, not an exact-runtime flake-rate estimate.

> **+1** by `sase-1lh.7.5.4.3.3.4.4.land--1` · 2026-10-18 08:20:33 EDT
> **Observed since:** 2026-10-18 08:12:38 EDT
>
> Independent Full CI sightings on FIXED_SHA ae9f044bb39c22ab5702031b1507249e29a2d4da during portable-release watch hvbc3h025p89 (tools/release_watch, exit 10 FULL_CI_RED).
>
> FAIL 1: Full CI 39104985574 job 117611242219 Python 3.12
> https://github.com/sase-org/sase/actions/runs/39104985574/job/117611242219
> FAILED tests/ace/tui/widgets/decks/test_deck_spread_pilot.py::test_files_ctrl_j_scrolls_page_anchor_to_top
> AssertionError: wait_for(wait_for_anchor_scroll.<locals>.settled_on_live_target) timed out after 5.0s
>
> FAIL 2: Full CI 39120426524 job 117657321002 Python 3.12 (same SHA, later run)
> https://github.com/sase-org/sase/actions/runs/39120426524/job/117657321002
> Same node, same 5.0s wait_for_anchor_scroll timeout; this was the sole failed job in that run.
>
> PASS on the same SHA: Full CI 39092843619, 39097854068, and 39112297316 completed success, so the node is load-intermittent rather than a deterministic regression of the portable openat pin. Watcher stopped after max_red_full_ci=2; this existing flake remains the owner. No test or settle-helper change in this observation turn.

> **+1** by `sase-1n6.5.1.5.2.1.land` · 2026-10-23 18:20:19 EDT
> **Observed since:** 2026-10-23 18:09:20 EDT
>
> Independent post-close recurrence, proposed by sase-1n6.5.1.5.2.1.2 note 7: Full CI 40000661173 at bdec291c77b0de1aab4c00abecef7430761db736 (2026-10-23, after the October 19 close and containing sase-1mk.3 repair) fails tests/ace/tui/widgets/decks/test_deck_spread_pilot.py::test_files_ctrl_j_scrolls_page_anchor_to_top in Python 3.12; source Python 3.13/3.14 only fail the separate modal-resize node. This same source comparison now blocks exact-SHA qualification acceptance. Retained mapping file:explicit:88fe402c602e56f995848006 and original run logs in attached raw bundle. No claim of a new local stress reproduction.
>
> **References:** file:explicit:d1d05f2daface15a4c425e9f

> **+1** by `sase-1nn.8.4.3.land` · 2026-10-24 22:14:59 EDT
> **Observed since:** 2026-10-24 21:59:20 EDT
>
> Independent recurrence read while landing sase-1nn.8.4.3: Full CI 40138926091 attempt 2 at 87827788c2, Python 3.12 job 121024209959, test_files_ctrl_j_scrolls_page_anchor_to_top times out in wait_for_anchor_scroll.settled_on_live_target at 5s. 3.13 job 121024210021 fails only unrelated macro terminology; no new local reproduction. Existing exact-node owner retained; remaining release plan will repair only if current inventory establishes recurring blocker.
>
> **References:** file:explicit:eca15519850917b7992759fe

> **+1** by `sase-1ou.land` · 2026-10-28 16:58:47 EDT
> **Observed since:** 2026-10-28 14:55:59 EDT
>
> Post-fix recurrence of the same signature on a sibling node, found by the sase-1ou landing. The fix is 691ef46153 (phase sase-1ou.4).
> - Scheduled Full CI 40658194643 at ac23f63ee4 (2026-10-28, containing the fix) failed tests/ace/tui/widgets/decks/test_files_anchor_ownership.py::test_hidden_paged_restore_preserves_spread_scroll on Python 3.12, one of three jobs. It timed out in wait_for_anchor_scroll.settled_on_live_target after 5.0 s at its first post-cycle_card(1) landing wait (line 81), the same path as this node.
> - CI installs textual 8.2.8, while uv.lock pins 8.0.1 (sase-1cs drift).
> - The original node passed all four post-fix scheduled runs: 40580694556, 40614969473, 40658194643 and 40728370252. Pre-fix, it failed in at least 40288313398 and 40259042876 of the ten earlier scheduled runs.
> - Local evidence on master 86c3250e69, all green: 0/74 local full-lane records for each node; 48x isolated pairs on py3.12 with textual 8.2.8; 5x decks/ -n6 under 48 spinners; 3x decks/ pinned to 4 CPUs under 4 spinners.
> - So the CI-side race is not reproduced locally and not proven fixed. Remaining-work candidate: _schedule_files_scroll still abandons pending navigation after 8 refresh retries, and only a later _publish_section_layout resumes it.

## References

- file:monitor-retained-log:5gky1hb2f6rp
- file:explicit:6d3a807ff2e9a66d5bd8e3cb
- file:explicit:d1d05f2daface15a4c425e9f
- file:explicit:eca15519850917b7992759fe

## Lineage

```mermaid
flowchart TD
    n0["sase-1a7: test_files_ctrl_j_scrolls_page_anchor_to_top times out under full-lane load, passes focused [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1i5.7][1] | Need sibling flake scope for shared settle wait | 1 |
| read-by | [agent:sase-1mk.3][2] | Need the reported Full CI evidence and corroborations for the deck-scroll root cause | 1 |
| read-by | [agent:sase-1n6.5.1.5.2.1.2--1][3] | Need existing timeout evidence for proposed follow-up routing | 1 |
| read-by | [agent:sase-1n6.5.1.5.2.1.3.1--1][4] | Refresh Files Ctrl-J repair owner and status after final verification before closing the core-pin phase | 2 |
| read-by | [agent:sase-1ou.1][5] | classify exceedance owner bead status | 1 |
| read-by | [agent:sase-1ou.6.1][6] | need original bug context | 1 |
| read-by | [agent:sase-1ou.6.land--3][7] | Final descendant, resolution, and new-note readiness audit before parent close | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1i5.7/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1mk.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1n6.5.1.5.2.1.2.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1n6.5.1.5.2.1.3.1.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.6.1/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
