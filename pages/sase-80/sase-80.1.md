# Bead: sase-80.1 — Live axe state path resolution

[Bead Pages](../README.md) / [sase-80](README.md) / sase-80.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-80.1`
**Created:** 2026-07-19 21:56:54 EDT
**Plan:** [202607/axe\_test\_isolation\_leak.md](https://github.com/sase-org/sase--plans/blob/main/202607/axe_test_isolation_leak.md)

## Description

'Live axe state path resolution' section: replace import-time axe state-dir constants with live path functions so the autouse test-home isolation actually covers axe lifecycle state, and migrate all src and test call sites.

## Notes

[2026-07-20T12:06:15Z · bryanbugyi34@gmail.com] COMMIT: 4bcabb31e

[2026-07-30T22:11:03Z · bryanbugyi34@gmail.com] [2026-07-20T12:04:30Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Replaced frozen axe state constants with live accessors, migrated source and tests (including the derived orchestrator PID path), and added a post-import SASE_HOME redirection regression test. Verification: 280 focused tests passed; format, lint, validation, and the full non-TUI test gate passed. The raw full gate exposed the separate pytest lifecycle leak tracked by sase-80.2 and was stopped after its isolated fake-home daemons caused resource exhaustion.

## Dependencies

- **Blocks:** [sase-80.2](sase-80.2.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-80.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-80.1/README.md) | [sase-80.1](sase-80.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cc99b7a`](https://github.com/sase-org/sase/commit/cc99b7a3bbb13ab7273abe1d44e3aed9d6852bf3) | fix(axe): resolve state paths at call time (sase-80.1) | [sase-80.1](sase-80.1.md) | 2026-07-20 08:06:19 EDT |
