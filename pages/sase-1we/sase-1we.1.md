# Bead: sase-1we.1 — Rust core computes a pace block on every Output

[Bead Pages](../README.md) / [sase-1we](README.md) / sase-1we.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1j2.md) · **Assignee:** `sase-1we.1` · **Size:** medium
**Created:** 2026-12-02 10:00:23 EST · **Closed:** 2026-12-02 10:47:47 EST
**Plan:** [202612/stats\_project\_commit\_pace.md](https://github.com/sase-org/sase--plans/blob/main/202612/stats_project_commit_pace.md)

## Description

core_pace: in the linked sase-core repo, add ProjectStatsPaceWire (effective window, commits_per_day, local-date daily counts) to ProjectStatsOutputWire and fill it for every repo, project, and portfolio Output, with invariants and tests.

## Notes

[2026-12-02T15:47:33Z · sase-1we.1] PROPOSED FOLLOW-UP: sase-core_py telemetry::timeout_tests::tool_run_show_releases_gil_while_waiting failed under sase tool run check with gil_wait=101.19ms vs 100ms, then passed isolated in 0.08s on the same tree — load-timing flake, unrelated to pace (cite closed sase-1p6 tool_run contention family).

[2026-12-02T15:47:47Z · sase-1we.1] Added ProjectStatsPaceWire and filled output.pace for repo, project, and portfolio Outputs in sase-core. Verified: empty repo is measured zero pace; unavailable Output has pace None; 7-day range yields window_days=7.0 and 8 daily buckets with a quiet day; first-commit clamp, all-time start, one-day floor, committer-date buckets, shared-SHA once, and portfolio earliest-first-commit; pre-pace JSON deserializes; Python binding round-trip carries commits_per_day/window_days/first_day/daily. sase_core project_stats tests passed. sase tool run check clippy passed; sase_core_py GIL timing flake recorded as PROPOSED FOLLOW-UP.

## Dependencies

- **Blocks:** [sase-1we.2](sase-1we.2.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1we.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1we.1/README.md) | [sase-1we.1](sase-1we.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@72a1479`](https://github.com/sase-org/sase-core/commit/72a1479593172d01951085990bee03c85ef92fb6) | feat(project-stats): report commit pace per output | [sase-1we.1](sase-1we.1.md) | 2026-12-02 10:50:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1we.1][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1we.1/README.md

<!-- sase:referenced-by:end -->
