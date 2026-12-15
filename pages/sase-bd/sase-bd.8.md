# Bead: sase-bd.8 — Repair the live store under an approval gate

[Bead Pages](../README.md) / [sase-bd](README.md) / sase-bd.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bd.8` · **Size:** small
**Created:** 2026-07-30 13:45:30 EDT · **Closed:** 2026-07-30 15:56:59 EDT
**Plan:** [202607/bead\_close\_integrity.md](https://github.com/sase-org/sase--plans/blob/main/202607/bead_close_integrity.md)

## Description

repair: run the guarded projection repair against the live beads sidecar, verify the diff shape mechanically before committing, then restore the lost note revisions the research report deferred until the write path was safe.

## Notes

[2026-07-30T22:53:47Z · sase-bd.9.land] Lost-note restore outcome, recorded by the sase-bd.9 land agent because phase sase-bd.9.4 (lost-notes) closed without writing it and this bead's own close in the repair phase left it absent -- the omission that created sase-bd.9. Outcome: APPROVED AND RUN. The sase-bd.9.4 agent measured 301 beads carrying 393 dropped note revisions, created durable approval gate custom-69fcbb88-1a72-4c3e-b8f0-6393c0c29fac whose approve path was exactly 'sase bead history --lost-notes --restore --yes', and stopped without mutating anything while the gate was pending. The user approved it afterwards and the gate executor ran the restore: beads commit 44648af 'chore(beads): restore 393 lost note revisions' touched only events/streams/*.jsonl. Verified now from this workspace: 'sase bead history --lost-notes' reports 'No lost note revisions found.', and 'sase bead doctor' reports no projection drift with the census unchanged at 450 redundant close events across 312 beads (2 in the last 7 days). No approval was inferred or implied by an agent at any point.

## Dependencies

- **Depends on:** [sase-bd.7](sase-bd.7.md) ✓ · ⧖ 2026-07-30
