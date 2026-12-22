# Bead: sase-23c — One-sample 0% agy reading is counted as a reset, so its return shows as about 88% of false burn

[Bead Pages](../README.md) / sase-23c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-232--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-232.md) · **Size:** large
**Created:** 2026-12-22 12:27:14 EST

## Description

The agy collector sometimes records a single reading of 0% used with a reset seven days out, and the next probe returns to the real value and reset time. Burn accounting reads the drop plus the moved reset as a refill, then counts the whole return as new burn.

Observed on athena in `~/.sase/provider_usage_history.sqlite` (agy, `gemini-weekly`, all from the probe source):

| Time (EST)     | Used   | Resets at   |
| -------------- | ------ | ----------- |
| 12-21 12:00:45 | 87.41% | 12-24 08:32 |
| 12-21 12:02:52 | 0.0%   | 12-28 12:02 |
| 12-21 12:08:11 | 88.0%  | 12-24 08:32 |

`sase stats usage` then reports `24h 91%/day` where about 3%/day was really burned, and 148% burned over four days where about 60% was. The reset count and the reset ledger also gain two false resets.

This is not a regression from the burn-rate work (sase-232): the older pace arithmetic counted the same 88 points. The approved sase-232 plan did not cover it.

Open questions for the fix: whether to reject the reading in the agy collector, in the history writer, or to ignore it when reading (which would also correct stored history), and how to tell it apart from a real reset followed by fast use. A strong signal is that the reset time moves back to its earlier value.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/provider_usage/history/burn.rs (classify_step) and reduce.rs (detect_reset); source reading from the agy usage collector`

Record weekly readings 87.4% (reset T), then 0% (reset T+4d), then 88% (reset T) a few minutes apart, and run: sase stats usage -r 24h -j. range_stats.burned_pp rises by 88 and reset_count by 2.

agy burn rate, Burned totals, Fastest Burn, reset counts, and the outlook projection are wrong for as long as the reading stays in the range.

## Notes

[2026-12-22T17:27:44Z · sase-232--code] Confirmed on live data the same day: once the 0% reading aged out of the 24h range, agy's 24h rate fell from 91%/day to 2.8%/day with no other change.

## Lineage

```mermaid
flowchart TD
    n0["sase-23c: One-sample 0% agy reading is counted as a reset, so its return shows as about 88% of false burn [open]"]
```
