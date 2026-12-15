# Bead: sase-6k.1 — Rust core metric store and query engine

[Bead Pages](../README.md) / [sase-6k](README.md) / sase-6k.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6k.1`
**Created:** 2026-07-17 11:25:35 EDT
**Plan:** [202607/telemetry\_inhouse\_graphs.md](https://github.com/sase-org/sase--plans/blob/main/202607/telemetry_inhouse_graphs.md)

## Description

'Rust core metric store and query engine' section: add a SQLite-backed metric sample store with delta ingestion, instant/range queries, rollups, and retention to sase-core; expose it through sase_core_rs bindings and release a 0.5.x wheel.

## Notes

[2026-07-17T16:15:36Z · bryanbugyi34@gmail.com] COMMIT: 646cb0c

[2026-07-30T22:02:01Z · bryanbugyi34@gmail.com] [2026-07-17T16:12:13Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented sase-core SQLite telemetry storage with WAL and bounded busy timeouts; transactional delta/gauge/histogram batches; instant/range grouping, rates, and interpolated quantiles; raw-to-5m-to-1h rollups; configurable retention/prune; store freshness stats; corruption quarantine/recovery; and five registered PyO3 APIs. Added Rust coverage for multi-writer concurrency, delta aggregation, gauge staleness, quantiles, rollups/retention, corruption recovery, plus Python binding round trips. Verified cargo fmt, workspace Clippy with warnings denied, full workspace tests, and a release-mode ABI3 wheel install/import/API smoke test. Release-owned Cargo versions were intentionally left unchanged for release-plz to publish the next 0.5.x wheel after merge.

## Dependencies

- **Blocks:** [sase-6k.3](sase-6k.3.md) ✓ · ⧖ 2026-07-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6k.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6k.1/README.md) | [sase-6k.1](sase-6k.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@646cb0c`](https://github.com/sase-org/sase-core/commit/646cb0c51f30d2e6995e3544846daae7f9292f0e) | feat(telemetry): add SQLite metric store and queries (sase-6k.1) | [sase-6k.1](sase-6k.1.md) | 2026-07-17 12:15:36 EDT |
