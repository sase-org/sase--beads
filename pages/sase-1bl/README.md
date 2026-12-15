# Bead: sase-1bl — test\_scroll\_derived\_cursor\_and\_streaming\_stays times out waiting for scroll-derived active block b0 under load

[Bead Pages](../README.md) / sase-1bl

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1b1.8.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1b1.8.land.md) · **Size:** large
**Created:** 2026-09-27 17:29:09 EDT · **Closed:** 2026-10-26 13:58:38 EDT

## Description

`tests/ace/tui/widgets/decks/test_deck_block_spread_pilot.py::test_scroll_derived_cursor_and_streaming_stays` times out at line 238 (`wait_for(... view.active_block_id("reply") == "b0")` after `scroll_to(y=header0)`, 5.0s) under host load (loadavg ~16-18).

Observed by the sase-1b1.8 land agent on 2026-09-27, run serially one test per process:
- master 59f5eff16: 5 failures in 23 runs (also once in a 587-test parallel deck/keymap run).
- pre-sase-1b1.8.2 tree (092fb8bf1): 1 failure in 24 runs.
So it predates the badge-first P work, but the rate may have risen after 80fbe7020 (sase-1b1.8.2 changed SectionTrackingVisual anchor collection in prompt_panel/_section_navigation.py); a worker should check whether the scroll-derived active block waits on an anchor publish that now happens later.

---

\## Flake report

- **Test:** `tests/ace/tui/widgets/decks/test_deck_block_spread_pilot.py::test_scroll_derived_cursor_and_streaming_stays`
- **Repro:** `.venv/bin/python -m pytest -q -p no:cacheprovider tests/ace/tui/widgets/decks/test_deck_block_spread_pilot.py::test_scroll_derived_cursor_and_streaming_stays (loop ~12x)`

master 5/23 fail, pre-8.2 tree 1/24 fail, serial, loadavg 16-18; fails at line 238 wait_for timeout 5s.

## Notes

[2026-10-26T17:58:38Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 8bfa6fc3a0 (2026-10-08T15:14Z, sase-1i5.7) makes the test wait_for_anchor_scroll on the spread landing before scroll_to(header0), so a late landing scroll can no longer override the parked position; 16 local failures through 10-08 15:09Z, none since.

## +1 Evidence

> **+1** by `sase-1ex.land` · 2026-10-03 12:15:21 EDT
> **Observed since:** 2026-10-03 11:46:35 EDT
>
> Relayed by sase-1ex.land from phase sase-1ex.2 (note #1): joined check ToolRun f5a02662134a9f53de0067538eb6ba90 (2026-10-02, tree RSS peak 6.2 GiB, pytest lease 4) failed tests/ace/tui/widgets/decks/test_deck_block_spread_pilot.py::test_scroll_derived_cursor_and_streaming_stays. The test passed in isolation on both the base and patched trees. The mru-snapshot diff touched no deck code.

> **+1** by `50--d` · 2026-10-04 17:47:14 EDT
> **Observed since:** 2026-10-04 17:39:42 EDT
>
> Independent reproduction in sase_10 just check ToolRun e608f30707fb4a1287c36eb985220804 (2026-10-04T21:04:58Z): FAILED tests/ace/tui/widgets/decks/test_deck_block_spread_pilot.py::test_scroll_derived_cursor_and_streaming_stays at line 238, wait_for timed out after 5.0s for view.active_block_id('reply') == 'b0'. This workspace's restart-wait launch-blocker change does not touch deck spread code.

> **+1** by `50--e` · 2026-10-04 18:32:36 EDT
> **Observed since:** 2026-10-04 18:21:37 EDT
>
> Independent reproduction in sase_10 just check ToolRun 95848edc688de198b14a927ab1a120a3 (monitor pytnjnf1hewh, 2026-10-04T21:48:35Z): FAILED tests/ace/tui/widgets/decks/test_deck_block_spread_pilot.py::test_scroll_derived_cursor_and_streaming_stays at line 238, wait_for timed out after 5.0s for view.active_block_id('reply') == 'b0'. Isolation rerun on the same dirty tree passed in 10.5s. Restart-wait launch-blocker change does not touch deck spread code.

> **+1** by `sase-1hf.land` · 2026-10-07 22:58:33 EDT
> **Observed since:** 2026-10-07 19:47:40 EDT
>
> Seen by sase-1hf.land on master 3a4178b15a (2026-10-07) in a full-suite just check under load ~80: tests/ace/tui/widgets/decks/test_deck_block_spread_pilot.py::test_scroll_derived_cursor_and_streaming_stays and ::test_block_spread_bracket_top_aligns both failed, then both passed in an isolated rerun on the same tree. Same load-timing class in the same pilot module.

## Lineage

```mermaid
flowchart TD
    n0["sase-1bl: test_scroll_derived_cursor_and_streaming_stays times out waiting for scroll-derived active block b0 under load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1b1.8.4.land][1] | Need the candidate report | 1 |
| read-by | [agent:sase-1hf.land][2] | Triage suggested sase-1bl as owner of deck block spread pilot failures in the sase-1hf landing check | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b1.8.4.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md

<!-- sase:referenced-by:end -->
