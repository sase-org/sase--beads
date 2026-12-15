# Bead: sase-74.1 — Clan scope in the cleanup planner core

[Bead Pages](../README.md) / [sase-74](README.md) / sase-74.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-74.1`
**Created:** 2026-07-19 08:16:41 EDT
**Plan:** [202607/agent\_cleanup\_clan\_scope.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_cleanup_clan_scope.md)

## Description

'Clan scope in the cleanup planner core' section: add a first-class clan scope to the Rust cleanup wire and planner in sase-core, mirror it in the Python wire, target mapping, and reference planner, and prove parity with tests on both sides.

## Notes

[2026-07-19T12:45:08Z · bryanbugyi34@gmail.com] COMMIT: 15349d50d

[2026-07-30T22:07:01Z · bryanbugyi34@gmail.com] [2026-07-19T12:37:46Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented additive clan scope wire fields and selection semantics in sase-core and Python, including generation filtering, target mapping, Rust/Python parity, active parallel-family dismissal gating, and workflow cascade coverage. Verification: Rust fmt/clippy/full workspace tests passed; Python lint/validation and focused cleanup tests passed; full Python suite reached 19010 passed with one unrelated xdist sleep-mock interference failure that passed in isolation.

[2026-07-30T22:07:05Z · bryanbugyi34@gmail.com] [2026-07-19T12:44:21Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 9d561ea

## Dependencies

- **Blocks:** [sase-74.2](sase-74.2.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-74.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-74.1/README.md) | [sase-74.1](sase-74.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@9d561ea`](https://github.com/sase-org/sase-core/commit/9d561eaa69cd67b6fff0af3ce695982b5a1f3250) | feat(agent-cleanup): add clan planning scope (sase-74.1) | [sase-74.1](sase-74.1.md) | 2026-07-19 08:44:20 EDT |
| sase | [`dc0fa09`](https://github.com/sase-org/sase/commit/dc0fa09f9bb986d88ad22c67f91ab020ce1a63fd) | feat(agent-cleanup): mirror clan planning scope (sase-74.1) | [sase-74.1](sase-74.1.md) | 2026-07-19 08:45:17 EDT |
