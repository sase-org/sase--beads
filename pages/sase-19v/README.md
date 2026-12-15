# Bead: sase-19v — test\_legacy\_no\_commit\_state\_maps\_to\_approve\_choice hits WaitForScreenTimeout under full-lane load

[Bead Pages](../README.md) / sase-19v

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17d.12.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17d.12.land/README.md) · **Size:** large
**Created:** 2026-09-25 19:46:50 EDT · **Closed:** 2026-10-27 09:02:57 EDT

## Description

\## Flake report

- **Test:** `tests/test_approve_options_modal_state.py::test_legacy_no_commit_state_maps_to_approve_choice`
- **Repro:** `just check` (6-worker full lane)

Proposed by sase-17d.12.2 note #10 (monitor j075kj66xtkd, ToolRun 181640206aaedbb9cd6afd796ecec0bd, 2026-09-25). The node failed with WaitForScreenTimeout under 6-worker load and passed in isolation on the same tree. Fail rate from that report: 1 full-lane failure, then a pass in isolation. Not caused by the spread-separator diff. The land agent did not re-run the full lane.

---

\## Flake report

- **Test:** `tests/test_approve_options_modal_state.py::test_legacy_no_commit_state_maps_to_approve_choice`
- **Repro:** `just check`

\## Flake report

- **Test:** `tests/test_approve_options_modal_state.py::test_legacy_no_commit_state_maps_to_approve_choice`
- **Repro:** `just check` (6-worker full lane)

Proposed by sase-17d.12.2 note #10 (monitor j075kj66xtkd, ToolRun 181640206aaedbb9cd6afd796ecec0bd, 2026-09-25). The node failed with WaitForScreenTimeout under 6-worker load and passed in isolation on the same tree. Fail rate from that report: 1 full-lane failure, then a pass in isolation. Not caused by the spread-separator diff. The land agent did not re-run the full lane.

## Notes

[2026-10-27T13:02:57Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_legacy_no_commit_state_maps_to_approve_choice has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-19v: test_legacy_no_commit_state_maps_to_approve_choice hits WaitForScreenTimeout under full-lane load [closed]"]
```
