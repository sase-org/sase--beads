# Bead: sase-80.2 — Pytest lifecycle guard and daemon env hygiene

[Bead Pages](../README.md) / [sase-80](README.md) / sase-80.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-80.2`
**Created:** 2026-07-19 21:56:58 EDT
**Plan:** [202607/axe\_test\_isolation\_leak.md](https://github.com/sase-org/sase--plans/blob/main/202607/axe_test_isolation_leak.md)

## Description

'Pytest lifecycle guard and daemon env hygiene' section: refuse axe daemon start/stop/restart under pytest without an explicit override, and scrub pytest variables from the spawned daemon environment.

## Notes

[2026-07-20T12:35:49Z · bryanbugyi34@gmail.com] COMMIT: 92db539e4

[2026-07-30T22:11:06Z · bryanbugyi34@gmail.com] [2026-07-20T12:34:04Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented pytest lifecycle guards for axe start, stop, and restart before side effects; added explicit SASE_AXE_ALLOW_LIFECYCLE_IN_TESTS=1 fixture override; scrubbed all PYTEST_* keys from daemon environments; added early missing daemon home/cwd failure; and added focused regression coverage. Focused lifecycle suite: 60 passed. just check static/project stages passed; full pytest completed twice with 19663 passed and only unrelated host-load-sensitive TUI failures, each relevant first-run failure passing in isolation.

## Dependencies

- **Depends on:** [sase-80.1](sase-80.1.md) ✓ · ⧖ 2026-07-19
- **Blocks:** [sase-80.3](sase-80.3.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-80.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-80.2/README.md) | [sase-80.2](sase-80.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`969970b`](https://github.com/sase-org/sase/commit/969970bcb7a7cdd757cb78bcfe5eaf2bdef9e2e9) | fix(axe): guard daemon lifecycle under pytest (sase-80.2) | [sase-80.2](sase-80.2.md) | 2026-07-20 08:35:53 EDT |
