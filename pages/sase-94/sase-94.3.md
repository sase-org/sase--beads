# Bead: sase-94.3 — Bidirectional claim reconciler

[Bead Pages](../README.md) / [sase-94](README.md) / sase-94.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-94.3` · **Size:** medium
**Created:** 2026-07-25 07:37:01 EDT
**Plan:** [202607/claimed\_bead\_publication\_race.md](https://github.com/sase-org/sase--plans/blob/main/202607/claimed_bead_publication_race.md)

## Description

'Bidirectional claim reconciler' section: give the bead_claim_checks chop an acquire pass that claims beads for live unpromoted unmarked agents, keeping the zero-candidate tick free of bead-store reads and the release pass's ordering invariant intact.

## Notes

[2026-07-25T13:39:41Z · bryanbugyi34@gmail.com] COMMIT: eeae5b383

[2026-07-30T22:16:01Z · bryanbugyi34@gmail.com] [2026-07-25T13:38:23Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented marker-aware bidirectional bead_claim_checks reconciliation: live unpromoted unmarked agents acquire and persist claims, dead-agent release ordering is preserved, zero-candidate ticks avoid bead-store reads, config text updated, and acquire/release lifecycle tests added. Verification: targeted 50-test suite passed; just check passed.

## Dependencies

- **Depends on:** [sase-94.1](sase-94.1.md) ✓ · ⧖ 2026-07-25
- **Depends on:** [sase-94.2](sase-94.2.md) ✓ · ⧖ 2026-07-25
- **Blocks:** [sase-94.4](sase-94.4.md) ✓ · ⧖ 2026-07-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-94.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-94.3/README.md) | [sase-94.3](sase-94.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2b7b71b`](https://github.com/sase-org/sase/commit/2b7b71b608e7a943d3aa6dd3115d48b829e23130) | fix: reconcile missing pre-launch bead claims (sase-94.3) | [sase-94.3](sase-94.3.md) | 2026-07-25 09:39:47 EDT |
