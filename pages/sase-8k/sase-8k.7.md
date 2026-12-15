# Bead: sase-8k.7 — TUI sync checks, indicator, and update keymap leg

[Bead Pages](../README.md) / [sase-8k](README.md) / sase-8k.7

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8k.7` · **Size:** medium
**Created:** 2026-07-22 10:53:56 EDT
**Plan:** [sase/repos/plans/202607/agents\_sidecar\_repo.md](https://github.com/sase-org/sase--plans/blob/main/sase/repos/plans/202607/agents_sidecar_repo.md)

## Description

'TUI sync checks, indicator, and update keymap leg' section: add the cheap periodic per-project sync-status check, the distinct top-right sync indicator widget, and the agents leg of the `,U` comprehensive update.

## Notes

[2026-07-22T20:47:42Z · bryanbugyi34@gmail.com] COMMIT: ac662d8c2

[2026-07-30T22:13:03Z · bryanbugyi34@gmail.com] [2026-07-22T20:46:00Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented explicit no-network agents-sync status revalidation; configurable post-paint periodic checks with overlap coalescing; pure green top-bar pending indicator and tracked manual sync; and a third agents-repository leg in comprehensive update with no-network preview, ordered execution, per-project results, shared agents-sync task scope, and pre-restart refresh. Added focused unit/integration tests plus new/updated PNG goldens. Validation: SASE_PYTEST_WORKERS=8 just check passed (21,085 passed, 7 skipped); strict affected visual suite passed; cached Agents-tab j/k benchmark met the <16 ms target at 15.45 ms p95. Broader legacy clan/selected-tribe slow benchmarks remained host-sensitive above their separate budgets.

## Dependencies

- **Depends on:** [sase-8k.6](sase-8k.6.md) ✓ · ⧖ 2026-07-22
- **Blocks:** [sase-8k.8](sase-8k.8.md) ✓ · ⧖ 2026-07-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8k.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8k.7.md) | [sase-8k.7](sase-8k.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a075c01`](https://github.com/sase-org/sase/commit/a075c014fd5faed7f6c7556fca7d4db51286b891) | feat(ace): surface agents repository sync status (sase-8k.7) | [sase-8k.7](sase-8k.7.md) | 2026-07-22 16:47:46 EDT |
