# Bead: sase-70.2 — Rust core work statistics engine

[Bead Pages](../README.md) / [sase-70](README.md) / sase-70.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-70.2`
**Created:** 2026-07-18 22:19:34 EDT
**Plan:** [202607/statistics\_project\_changespec\_views.md](https://github.com/sase-org/sase--plans/blob/main/202607/statistics_project_changespec_views.md)

## Description

'Rust core work statistics engine' section: extend sase_core's agent_stats with per-project and per-ChangeSpec rollups (attribution normalization, spec-status join from .sase files, project filter, project/changespec runtime group-by variants), wire types, PyO3 bindings, and Rust tests.

## Notes

[2026-07-19T02:38:23Z · bryanbugyi34@gmail.com] COMMIT: 4238206

[2026-07-30T22:06:12Z · bryanbugyi34@gmail.com] [2026-07-19T02:36:31Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented Rust work-statistics attribution and rollups in sase-core: project/ChangeSpec request and response wires (schema v2), project filters for run and activity queries, commit-over-launch attribution with placeholder normalization, active/archive status joins, project and ChangeSpec runtime groupings, PyO3 round trips, and regression coverage. Verified with cargo fmt --all -- --check, cargo clippy --workspace --all-targets -- -D warnings, and cargo test --workspace.

## Dependencies

- **Blocks:** [sase-70.3](sase-70.3.md) ✓ · ⧖ 2026-07-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-70.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-70.2/README.md) | [sase-70.2](sase-70.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@4238206`](https://github.com/sase-org/sase-core/commit/4238206d67eb6e02663453343ef8f32a715c2312) | feat(agent-stats): add project and ChangeSpec work rollups (sase-70.2) | [sase-70.2](sase-70.2.md) | 2026-07-18 22:38:23 EDT |
