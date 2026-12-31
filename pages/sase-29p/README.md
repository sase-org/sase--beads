# Bead: sase-29p — Scoped timing recordings evict the full-lane baseline, causing 1h+ serial just check runs

[Bead Pages](../README.md) / sase-29p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29a--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29a.md) · **Size:** medium
**Created:** 2026-12-30 19:59:25 EST

## Description

\## Bug

- **Location:** `tests/_test_selection_timings.py (prune_recordings, estimate_serial_seconds) and tests/_test_selection.py (RULE_SERIAL_BUDGET_EXCEEDED)`

Eight `just test-scoped` runs in ~2 hours on athena evicted the full-lane timing recording from `~/.sase/test-selection/gh_sase-org__sase/timings/` because `prune_recordings` (`tests/_test_selection_timings.py:232`) keeps only the newest `KEEP_RECORDINGS = 8` files regardless of `mode`. All 8 surviving files are `mode="scoped"` (covering only 2,035 of 6,679 test files in total).

On a change touching `src/sase/core/runner_slots/_capacity_queue_lanes.py` and `src/sase/ace/tui/widgets/_queue_lanes.py` (ToolRun `22b19cd8481624222ea363d29b141cb2`, monitor `yqjfca57t7ce`), `.venv/bin/python tools/select_tests --explain` selected 880 of 6,679 files:

- Only 623 of 880 files (70.8%, below `DEFAULT_MIN_COVERAGE = 0.8`) remained in the merged timing table, so `estimate_serial_seconds` returned `seconds=None` (`reason="insufficient-timing-coverage"`).
- The 623 covered files alone already sum to `2905.1s` (48.4 min — 6.5x `max_serial_seconds = 444.0s`, extrapolated `4103.5s` / 68.4 min across all 880 files).
- Because `timings.available` was `False`, `select_tests` (`tests/_test_selection.py:485`) skipped `RULE_SERIAL_BUDGET_EXCEEDED`, fell back to the 25% file-count ratio (`880 / 6679 = 13.2%`), never offered the selection to the middle gear, and ran all 880 files serially (`path="serial"`, `granted=1`), causing a 1h `just check` verify monitor to time out after 33m in `test (scoped)` (after 19m 21s waiting for a check slot and 8m in lint/docs).

Reproduce on any host whose `timings/` directory has 8 recent `mode="scoped"` recordings (no full-lane recording left) and a diff touching a widely imported module (`880` selected files, `<80%` table coverage, known covered sum `> 444s`):
1. Run `.venv/bin/python tools/select_tests --explain`.
2. Observe `serial budget: no estimate (insufficient-timing-coverage; ...)` and `escalated: False`, even though the sum of known covered files alone exceeds `max_serial_seconds`.


Verify `just check` monitors with the default 1h timeout time out whenever a diff selects hundreds of files under a scoped-only timings table: the missing full-lane baseline drops coverage below 80%, suppresses `RULE_SERIAL_BUDGET_EXCEEDED` and the middle gear, and forces an ~1h+ serial `-n 1` pytest run even when the known subset alone is >6x over the 444s serial budget. Two fixes address both halves: retain at least the newest full-lane recording separately from scoped recordings in `prune_recordings`, and allow `RULE_SERIAL_BUDGET_EXCEEDED` (and middle gear) to fire whenever the known covered-file sum alone already exceeds `max_serial_seconds` regardless of coverage fraction.

## References

- file:monitor-retained-log:yqjfca57t7ce

## Lineage

```mermaid
flowchart TD
    n0["sase-29p: Scoped timing recordings evict the full-lane baseline, causing 1h+ serial just check runs [open]"]
```
