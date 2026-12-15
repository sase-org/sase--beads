# Bead: sase-1a6 — test\_chrome\_layout resize nodes fail on clean HEAD (terminal resize has no effect)

[Bead Pages](../README.md) / sase-1a6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0sp--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0sp.md) · **Size:** large
**Created:** 2026-09-25 21:30:58 EDT · **Closed:** 2026-10-26 13:53:40 EDT

## Description

\## CI failure

- **Node:** `tests/ace/tui/command_line/test_chrome_layout.py::test_chrome_recomposes_and_stays_aligned_on_resize`

Two of the three `test_chrome_layout.py` resize nodes fail deterministically on a
clean tree; the third is intermittent (see below):

- `test_chrome_recomposes_and_stays_aligned_on_resize[wide0-narrow0]`: FAIL —
  `assert widths[0] == widths[2] > widths[1]` gets `134 > 134`; resizing the
  terminal to the narrow size has no effect.
- `test_frame_width_cap_and_full_height_toggle_keep_the_labels`: FAIL —
  `assert frame.outer_size.width == 96` gets `160`; the frame never shrinks after
  `resize_terminal(100, 40)`.
- `test_popup_reclamps_when_the_terminal_shrinks`: intermittent — failed in the
  full lane (`assert 34 < 34`, card x unchanged) but passed once on a clean-HEAD
  focused rerun.

No overlap with the monitor_failed_count_leak diff, which touches only
`src/sase/monitor_state.py`, `agent_session_members.py`,
`_agent_status_apply.py`, `agent_tribe_summary.py`, and
`_agent_display_clan_roster.py` — none of which the command-line chrome reads.

Observed at HEAD `eba6b80d0` during monitored `just check` run `5gky1hb2f6rp`
(tool run `f612c7e28035a677677bc1779111476b`).

---

\## CI failure

- **Node:** `tests/ace/tui/command_line/test_chrome_layout.py::test_chrome_recomposes_and_stays_aligned_on_resize`

Reproduced on clean HEAD with the monitor_failed_count_leak diff stashed: focused pytest of the 3 nodes gives 2 deterministic failures (recomposes, frame_width_cap) with resize visibly not applied (widths stuck, card x unchanged). Not load timing.

## Notes

[2026-10-26T17:53:40Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tests/ace/tui/command_line/test_chrome_layout.py passes in full on HEAD (24 passed, including both resize nodes); 43314db7ad proved screen reflow in the resize waits. Master Gate green at HEAD.

## References

- file:monitor-retained-log:5gky1hb2f6rp

## Lineage

```mermaid
flowchart TD
    n0["sase-1a6: test_chrome_layout resize nodes fail on clean HEAD (terminal resize has no effect) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2v.grk][1] | Map current Master Gate failures to existing CI task beads | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2v.grk/README.md

<!-- sase:referenced-by:end -->
