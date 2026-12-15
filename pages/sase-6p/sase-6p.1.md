# Bead: sase-6p.1 — Gate option query language and envelope v2

[Bead Pages](../README.md) / [sase-6p](README.md) / sase-6p.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6p.1`
**Created:** 2026-07-17 19:40:41 EDT
**Plan:** [202607/gate\_option\_queries.md](https://github.com/sase-org/sase--plans/blob/main/202607/gate_option_queries.md)

## Description

'Gate option query language and envelope v2' section: implement the query parser, the unified option/branch/group model, the schema_version 2 envelope, and the selected-option execution and wait contract in src/sase/notification_gates/.

## Notes

[2026-07-18T00:06:35Z · bryanbugyi34@gmail.com] COMMIT: 789cbfe5d

[2026-07-30T22:03:08Z · bryanbugyi34@gmail.com] [2026-07-18T00:04:27Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented the schema v2 gate foundation: positional/canonical option-query parser; GateOption/GateGroup/branch model and strict v1 rejection; hashed query/options/groups/branches envelope; selected-option executor with single-branch subset validation, query-order execution, strongest feedback mode, and v2 response; poll/wait/debug projections; adapter auto-selection; parser, model, hashing, execution, polling, and debug tests. Verification: focused Ruff and mypy passed; 53 focused tests passed. Ran required just check after just install; it reached mypy and stopped only on 16 expected v1 API references in dependent producer/mobile/TUI files owned by sibling beads sase-6p.2+ (GateChoice/GateExtra/execute_gate_choice migration).

## Dependencies

- **Blocks:** [sase-6p.2](sase-6p.2.md) ✓ · ⧖ 2026-07-17
- **Blocks:** [sase-6p.3](sase-6p.3.md) ✓ · ⧖ 2026-07-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6p.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6p.1/README.md) | [sase-6p.1](sase-6p.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`789cbfe`](https://github.com/sase-org/sase/commit/789cbfe5d7974b601ba87eaef6c428c0c73bd3e5) | feat(notification-gates)!: add option-query gate contract (sase-6p.1) | [sase-6p.1](sase-6p.1.md) | 2026-07-17 20:06:35 EDT |
