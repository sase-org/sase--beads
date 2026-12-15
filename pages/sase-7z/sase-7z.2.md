# Bead: sase-7z.2 — Core bead model for size, nested plans, and cascades

[Bead Pages](../README.md) / [sase-7z](README.md) / sase-7z.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7z.2`
**Created:** 2026-07-19 21:09:51 EDT
**Plan:** [202607/epic\_phase\_sizes\_and\_child\_epics.md](https://github.com/sase-org/sase--plans/blob/main/202607/epic_phase_sizes_and_child_epics.md)

## Description

'Core bead model: phase size, nested plan beads, recursive cascades' section: add a size field to phase beads across the Rust wire/mutation/event/projection layers, expose it on work-plan phase assignments, make close/rm cascades recursive for nested plan children, and lock in wave-filter behavior with Rust tests.

## Notes

[2026-07-20T01:36:10Z · bryanbugyi34@gmail.com] COMMIT: 8704900

## Dependencies

- **Blocks:** [sase-7z.4](sase-7z.4.md) ✓ · ⧖ 2026-07-19
- **Blocks:** [sase-7z.5](sase-7z.5.md) ✓ · ⧖ 2026-07-19
- **Blocks:** [sase-7z.6](sase-7z.6.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7z.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7z.2/README.md) | [sase-7z.2](sase-7z.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@8704900`](https://github.com/sase-org/sase-core/commit/87049002493f0daea8d585c265f193084d150385) | feat(bead): support phase sizing and nested cascades (sase-7z.2) | [sase-7z.2](sase-7z.2.md) | 2026-07-19 21:36:09 EDT |
