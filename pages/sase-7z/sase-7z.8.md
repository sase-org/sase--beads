# Bead: sase-7z.8 — End-to-end smoke exercises

[Bead Pages](../README.md) / [sase-7z](README.md) / sase-7z.8

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7z.8`
**Created:** 2026-07-19 21:10:16 EDT
**Plan:** [202607/epic\_phase\_sizes\_and\_child\_epics.md](https://github.com/sase-org/sase--plans/blob/main/202607/epic_phase_sizes_and_child_epics.md)

## Description

'End-to-end smoke exercises' section: drive the full feature in a scratch project — validation failure modes, dry-run segment and model assertions per size, child-epic naming from env vars, recursive cascades, and bead show output — and report any gaps.

## Notes

[2026-07-20T14:20:05Z · bryanbugyi34@gmail.com] COMMIT: 7588b77

[2026-07-30T22:10:59Z · bryanbugyi34@gmail.com] [2026-07-20T14:19:15Z · bryanbugyi34@gmail.com] (restored 2026-07-30) ✓ Smoke tests completed successfully for phase sizes, child epic naming, and recursive cascades.

VERIFIED:
- Phase size validation: missing size rejected with [phase-size-missing], invalid size rejected with [phase-size-invalid]
- Dry-run segment routing: small→@phase_worker, medium→@phase_worker+#plan, large→@smartest+#plan
- Model override: explicit phase model beats size-based routing  
- Child epic naming: foo.2.1 under phase, foo.4 next-sibling, foo.2.1.1 deep nesting
- Parent lineage display in bead show (full chain up to root)
- Epic show CHILDREN section split into PHASES vs CHILD EPICS with size/tier
- Recursive close/rm cascades through all nested children without orphans
- bead doctor reports clean

POTENTIAL GAP FOUND:
Phase beads with child epics do not show CHILDREN section in bead show (implementation only renders CHILDREN for plan/epic-type beads, line 96 in cli_query.py). Per plan doc, phases should display their child epics.

## Dependencies

- **Depends on:** [sase-7z.4](sase-7z.4.md) ✓ · ⧖ 2026-07-19
- **Depends on:** [sase-7z.5](sase-7z.5.md) ✓ · ⧖ 2026-07-19
- **Depends on:** [sase-7z.6](sase-7z.6.md) ✓ · ⧖ 2026-07-19
- **Depends on:** [sase-7z.7](sase-7z.7.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7z.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7z.8/README.md) | [sase-7z.8](sase-7z.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase--plans | [`sase--plans@7588b77`](https://github.com/sase-org/sase--plans/commit/7588b77b9068c3cfc85c0514a50d3221c9f8a18f) | test: smoke test artifacts for phase sizing and child epics (sase-7z.8) | [sase-7z.8](sase-7z.8.md) | 2026-07-20 10:20:04 EDT |
