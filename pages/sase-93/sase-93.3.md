# Bead: sase-93.3 — Attribute residual-freeze soak failures to the fixed paths, not the wall-clock window

[Bead Pages](../README.md) / [sase-93](README.md) / sase-93.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-93.3` · **Size:** small
**Created:** 2026-07-25 07:27:20 EDT
**Plan:** [202607/restore\_green\_ci.md](https://github.com/sase-org/sase--plans/blob/main/202607/restore_green_ci.md)

## Description

'Phase: soak-attribution' section: make the lowered-threshold soak assertion fail only on watchdog events implicating the deliberately blocked paths, so unrelated bounded renders on loaded runners stop failing it.

## Notes

[2026-07-25T12:17:26Z · bryanbugyi34@gmail.com] COMMIT: 1df9b242c

[2026-07-30T22:15:47Z · bryanbugyi34@gmail.com] [2026-07-25T12:14:53Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented stack-based residual-freeze soak attribution in tests/ace/tui/test_residual_freeze_soak.py. The assertion now records per-window stack markers and only attributes watchdog events whose sampled UI-thread stack contains those markers; unrelated in-window renders and worker-only diagnostic stacks are ignored. Raised the keypress deadline to 3s while keeping it below the deliberate 5s blocked-worker timeout for overloaded runner stability. Verified focused residual-freeze tests, the single soak under synthetic CPU contention, and reran just check; just check still fails in unrelated core launch/LLM alias tests outside this phase.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-93.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-93.3/README.md) | [sase-93.3](sase-93.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a908b57`](https://github.com/sase-org/sase/commit/a908b578f32f18e93a116f13ceb5c97eaf71e8d4) | test: harden residual-freeze soak attribution (sase-93.3) | [sase-93.3](sase-93.3.md) | 2026-07-25 08:18:29 EDT |
