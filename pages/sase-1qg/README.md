# Bead: sase-1qg — test\_reset\_to\_auto\_matches\_fresh\_decision times out in wait\_for under a loaded full suite

[Bead Pages](../README.md) / sase-1qg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1q4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q4.land.md) · **Size:** large
**Created:** 2026-10-31 07:31:49 EDT · **Closed:** 2026-11-27 10:10:33 EST

## Description

\## Flake report

- **Test:** `tests/ace/tui/widgets/decks/test_deck_view_main_pilot.py::test_reset_to_auto_matches_fresh_decision`
- **Repro:** `sase tool run check (ToolRun 36a999e251b12a4bd9998cd06b24f614)`

Reported by sase-1q4.2 note #3 (epic sase-1q4, vocab phase, 2026-10-30): under the loaded full-suite lane of sase tool run check 36a999e251b12a4bd9998cd06b24f614 the pilot test failed with a wait_for timeout; rerun in isolation on the unchanged tree it passed. 1 failure observed, parallel-only; serial isolation passes. The vocab phase did not touch deck-view code.

## Notes

[2026-11-27T15:10:33Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: The failure was a sase.ace.testing.wait_for timeout (then 5 s default) under load. 4a7ce0f330 (2026-11-07) made DEFAULT_WAIT_TIMEOUT 60 s as a hang detector in src/sase/ace/testing/wait.py, and settle_view (tests/ace/tui/widgets/decks/_deck_view_main_support.py:97) uses that default. The test moved to _deck_view_main_policy_tests.py (5ce5edfd88) and has 0 failures in 489 local full runs since 11-08.

## Lineage

```mermaid
flowchart TD
    n0["sase-1qg: test_reset_to_auto_matches_fresh_decision times out in wait_for under a loaded full suite [closed]"]
```
