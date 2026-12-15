# Bead: sase-7z.6 — Bead show for sized phases and child epics

[Bead Pages](../README.md) / [sase-7z](README.md) / sase-7z.6

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7z.6`
**Created:** 2026-07-19 21:10:10 EDT
**Plan:** [202607/epic\_phase\_sizes\_and\_child\_epics.md](https://github.com/sase-org/sase--plans/blob/main/202607/epic_phase_sizes_and_child_epics.md)

## Description

'sase bead show for sized phases and child epics' section: render phase size, split an epic's CHILDREN into phases versus child epics, show full parent lineage for nested beads, and reconcile the documented output with what the command actually prints.

## Notes

[2026-07-20T02:08:33Z · bryanbugyi34@gmail.com] COMMIT: 74f8fc41a

[2026-07-30T22:10:52Z · bryanbugyi34@gmail.com] [2026-07-20T02:06:43Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented sized phase rendering, grouped phase/child-epic sections, complete parent lineage, nested epic plan labeling, size-aware JSON output, CLI coverage, golden updates, and docs. Focused suite: 85 passed. Full just check static stages passed; full pytest had 81 pre-existing integration failures because pending epic fixtures omit the newly required phase size from sase-core, with 19,545 tests passing.

## Dependencies

- **Depends on:** [sase-7z.2](sase-7z.2.md) ✓ · ⧖ 2026-07-19
- **Blocks:** [sase-7z.8](sase-7z.8.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7z.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7z.6/README.md) | [sase-7z.6](sase-7z.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`6f9213b`](https://github.com/sase-org/sase/commit/6f9213b5b0a866398151b4830f3c74c015494daf) | feat(beads): show phase sizes and nested lineage (sase-7z.6) | [sase-7z.6](sase-7z.6.md) | 2026-07-19 22:08:37 EDT |
