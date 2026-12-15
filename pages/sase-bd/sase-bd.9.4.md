# Bead: sase-bd.9.4 — Put the lost-note restore to the user

[Bead Pages](../README.md) / [sase-bd.9](sase-bd.9.md) / sase-bd.9.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bd.9.4` · **Size:** small
**Created:** 2026-07-30 16:15:53 EDT · **Closed:** 2026-07-30 18:34:29 EDT
**Plan:** [202607/bead\_close\_integrity\_landing.md](https://github.com/sase-org/sase--plans/blob/main/202607/bead_close_integrity_landing.md)

## Description

lost-notes: re-measure the beads carrying dropped note revisions, present the restore to the user through an approval gate, run or decline it accordingly, and record the decision durably so it stops being absent.

## Notes

[2026-07-30T22:54:07Z · sase-bd.9.land] Backfilled by the sase-bd.9 land agent: this phase closed with no note, so its record was silent about what happened. Actual sequence: the phase agent measured 301 beads / 393 dropped note revisions, raised approval gate custom-69fcbb88-1a72-4c3e-b8f0-6393c0c29fac (approve path = 'sase bead history --lost-notes --restore --yes', decline path = no-op), waited, and stopped still blocked without running the restore or writing any note. The user approved the gate afterwards; the gate executor ran the restore as beads commit 44648af (393 revisions, events/streams/*.jsonl only). The phase's remaining 'done when' -- recording the outcome on sase-bd.8 -- was never met; the land agent has now written that note on sase-bd.8. Verified: 'sase bead history --lost-notes' reports none and 'sase bead doctor' shows no projection drift.

## Dependencies

- **Blocks:** [sase-bd.9.5](sase-bd.9.5.md) ✓ · ⧖ 2026-07-30
