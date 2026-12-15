# Bead: sase-7t.1 — Explicit chop-launch linkage scoping

[Bead Pages](../README.md) / [sase-7t](README.md) / sase-7t.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7t.1`
**Created:** 2026-07-19 19:47:02 EDT
**Plan:** [202607/chop\_lifecycle\_fixes\_v2.md](https://github.com/sase-org/sase--plans/blob/main/202607/chop_lifecycle_fixes_v2.md)

## Description

'Explicit chop-launch linkage scoping' section: register chop-agent linkage only for explicit runner launches and continuation respawns, scrub ambient SASE_CHOP_* from unrelated child agents, and isolate the leaking launcher tests from real axe state.

## Notes

[2026-07-20T00:35:03Z · bryanbugyi34@gmail.com] COMMIT: 3912356d6

[2026-07-30T22:10:20Z · bryanbugyi34@gmail.com] [2026-07-20T00:33:27Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Scoped launcher linkage to complete caller-supplied chop metadata or retry continuations; scrubbed ambient chop context from unrelated child envs; isolated launcher tests and added explicit, ambient-only, and retry regression coverage. Targeted tests and all static checks pass; full-suite parallel-only failures passed serially.

## Dependencies

- **Blocks:** [sase-7t.2](sase-7t.2.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7t.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7t.1/README.md) | [sase-7t.1](sase-7t.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1790e44`](https://github.com/sase-org/sase/commit/1790e441c2d37b2e61cdd919ca4c5106116af0e6) | fix: scope chop linkage to explicit launches (sase-7t.1) | [sase-7t.1](sase-7t.1.md) | 2026-07-19 20:35:08 EDT |
