# Bead: sase-61.2 — sase plan validate CLI command + Python facade

[Bead Pages](../README.md) / [sase-61](README.md) / sase-61.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-61.2`
**Created:** 2026-07-14 12:45:35 EDT
**Plan:** [202607/plan\_validate\_command\_1.md](https://github.com/sase-org/sase--plans/blob/main/202607/plan_validate_command_1.md)

## Description

Agents can run sase plan validate PLAN_FILE -t <tier> and get complete, colored, location-bearing diagnostics plus the expected tier schema on failure, with JSON parity.

## Notes

[2026-07-14T17:25:04Z · bryanbugyi34@gmail.com] COMMIT: 5bd135e93

[2026-07-30T21:52:48Z · bryanbugyi34@gmail.com] [2026-07-14T17:22:27Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented the sase-core-rs 0.3.4 typed facade and hermetic sase plan validate CLI with complete Rich diagnostics, expected-schema rendering, JSON parity, docs, and 23 focused tests covering every diagnostic family. Focused tests and all format/lint stages pass. Full repository verification is independently blocked by protected generated init drift and the pre-existing xprompt.skill TUI highlight failure.

## Dependencies

- **Depends on:** [sase-61.1](sase-61.1.md) ✓ · ⧖ 2026-07-14
- **Blocks:** [sase-61.3](sase-61.3.md) ✓ · ⧖ 2026-07-14
- **Blocks:** [sase-61.4](sase-61.4.md) ✓ · ⧖ 2026-07-14
- **Blocks:** [sase-61.6](sase-61.6.md) ✓ · ⧖ 2026-07-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-61.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-61.2/README.md) | [sase-61.2](sase-61.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4881a04`](https://github.com/sase-org/sase/commit/4881a04bfa1ede8580925fe14bae6935ca1eb620) | feat(plan): add strict plan validation command (sase-61.2) | [sase-61.2](sase-61.2.md) | 2026-07-14 13:25:09 EDT |
