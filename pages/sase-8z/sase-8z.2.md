# Bead: sase-8z.2 — Reuse the effort chooser in model override/edit flows

[Bead Pages](../README.md) / [sase-8z](README.md) / sase-8z.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8z.2` · **Size:** medium
**Created:** 2026-07-24 16:42:37 EDT
**Plan:** [202607/model\_override\_effort.md](https://github.com/sase-org/sase--plans/blob/main/202607/model_override_effort.md)

## Description

"Reuse the effort chooser in model override/edit flows" section: reorder the model catalog, generalize the existing effort picker, and wire effort-aware listed and Custom selections through override and edit.

## Notes

[2026-07-24T21:52:34Z · bryanbugyi34@gmail.com] COMMIT: 25cac9140

[2026-07-30T22:14:48Z · bryanbugyi34@gmail.com] [2026-07-24T21:51:08Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented provider-first model catalog ordering and reusable effort selection for Models-panel override/edit flows. Listed models and aliases now collect configured-default effort; custom single values preserve explicit known suffixes or prompt for effort; selectors retain per-member grammar; cancellation is write-free. Added focused interaction coverage and updated the two intentional effort chooser PNG goldens. Verification: just check passed.

## Dependencies

- **Depends on:** [sase-8z.1](sase-8z.1.md) ✓ · ⧖ 2026-07-24
- **Blocks:** [sase-8z.3](sase-8z.3.md) ✓ · ⧖ 2026-07-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8z.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8z.2/README.md) | [sase-8z.2](sase-8z.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`28c5c86`](https://github.com/sase-org/sase/commit/28c5c86d274f1fbdfb47f3b001384f419f5ab027) | feat(tui): preserve effort in model picker flows (sase-8z.2) | [sase-8z.2](sase-8z.2.md) | 2026-07-24 17:52:38 EDT |
