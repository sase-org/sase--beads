# Bead: sase-7t.3 — Graceful per-proposal skip on agent-name collision

[Bead Pages](../README.md) / [sase-7t](README.md) / sase-7t.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7t.3`
**Created:** 2026-07-19 19:47:06 EDT
**Plan:** [202607/chop\_lifecycle\_fixes\_v2.md](https://github.com/sase-org/sase--plans/blob/main/202607/chop_lifecycle_fixes_v2.md)

## Description

'Graceful per-proposal skip on agent-name collision' section: treat a taken explicit agent name as an idempotent per-proposal skip with a recorded reason instead of failing the whole run, releasing once-per keys for skipped proposals.

## Notes

[2026-07-20T00:31:45Z · bryanbugyi34@gmail.com] COMMIT: 93dded184

[2026-07-30T22:10:29Z · bryanbugyi34@gmail.com] [2026-07-20T00:28:15Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented per-proposal skips for sequential explicit-name collisions, including persisted name_collision reasons, once-per key release, transitive wait_on relinking, and continued launches. Derived-name and clan collisions remain hard failures. Focused and adjacent tests: 37 passed. All static just-check gates passed; two full-suite runs each reached 19,529 passed and 7 skipped with a distinct unrelated TUI timing flake that passed in isolation.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7t.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7t.3/README.md) | [sase-7t.3](sase-7t.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e39816a`](https://github.com/sase-org/sase/commit/e39816a1f2736c1cd54c9759cd2cca7796b52051) | fix(axe): skip explicit chop name collisions (sase-7t.3) | [sase-7t.3](sase-7t.3.md) | 2026-07-19 20:31:52 EDT |
