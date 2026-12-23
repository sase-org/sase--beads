# Bead: sase-240 — test\_picker\_commit\_ignores\_late\_footprint\_card\_after\_tab\_change fails when the clock's minute changes

[Bead Pages](../README.md) / sase-240

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23l.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.land/README.md) · **Size:** small
**Created:** 2026-12-23 11:14:48 EST

## Description

Found by sase-23l.10 (note 1) in its full check.

The test reads the Statistics range text before and after a wait and expects it unchanged.
That text holds the real time to the minute, so the test fails whenever the minute changes
in between.

**Fix:** pin the clock in
`tests/ace/tui/test_statistics_view_number_select_late_workers.py`, and check the file's
other tests for the same comparison.

---

\## Flake report

- **Test:** `tests/ace/tui/test_statistics_view_number_select_late_workers.py::test_picker_commit_ignores_late_footprint_card_after_tab_change`
- **Repro:** `sase tool run -k check`

Failed once in ToolRun 5025144372d5b38fb4456fffda057cbd (69723 passed), where the range text went from 08:55 to 08:56 during the test. It passes alone. It can fail serially too whenever a run crosses a minute boundary.

## Lineage

```mermaid
flowchart TD
    n0["sase-240: test_picker_commit_ignores_late_footprint_card_after_tab_change fails when the clock's minute changes [open]"]
```
