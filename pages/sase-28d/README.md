# Bead: sase-28d — 12 pager history goldens fail since 2026-12-30 UTC because the age of a 2020 fixture became 7y

[Bead Pages](../README.md) / sase-28d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.9.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 21:10:52 EST

## Description

Since 2026-12-30 00:00 UTC, 12 pager history goldens fail on every run (states past, past-frame and tombstone, both themes and both sizes).

Root cause: the fixture rows in `tests/pager/visual/test_history_png_snapshots.py` have the fixed committer time 2020-01-01 (`_FIXTURE_TIME`), but the age is computed from the real clock. `src/sase/pager/_time_band_vocab.py` counts a year as 365 days, so the chip went from `6y` to `7y` after 7 × 365 days. That is two days before the 2027 that the comment on `_FIXTURE_TIME` promises.

Suggested fix: pin the clock of the pager in these tests, and correct the comment. Accepting new goldens alone would fail again on 2027-12-30.

Found by the land agent of sase-252.1.9.1 in visual run cedddf4735034df0b3fb6c61b69ffecf. The epic does not touch the pager. sase-1f9 is a different, intermittent failure of the same test.

---

\## CI failure

- **Node:** `tests/pager/visual/test_history_png_snapshots.py::test_history_png_snapshot`

All 12 images differed on the first pass and on two serial recaptures. The only change is 6y to 7y, which follows from the date.

## Lineage

```mermaid
flowchart TD
    n0["sase-28d: 12 pager history goldens fail since 2026-12-30 UTC because the age of a 2020 fixture became 7y [open]"]
```
