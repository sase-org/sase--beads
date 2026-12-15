# Bead: sase-6k.3 — Local ingestion pipeline

[Bead Pages](../README.md) / [sase-6k](README.md) / sase-6k.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6k.3`
**Created:** 2026-07-17 11:25:45 EDT
**Plan:** [202607/telemetry\_inhouse\_graphs.md](https://github.com/sase-org/sase--plans/blob/main/202607/telemetry_inhouse_graphs.md)

## Description

'Local ingestion pipeline' section: replace prometheus_client accumulation and Pushgateway/exposition egress with in-house accumulators that flush batches to the core store; enable telemetry by default and drop the prometheus_client dependency.

## Notes

[2026-07-17T16:53:09Z · bryanbugyi34@gmail.com] COMMIT: 84ef71ce9

[2026-07-30T22:02:04Z · bryanbugyi34@gmail.com] [2026-07-17T16:50:28Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented in-house thread-safe Counter/Gauge/Histogram accumulators, delta batch flushing through sase_core_rs, periodic daemon and atexit runner flush paths, local retention/store configuration with telemetry enabled by default, legacy Prometheus config tolerance, prometheus_client dependency removal, and end-to-end ingestion coverage. Verified with just check.

## Dependencies

- **Depends on:** [sase-6k.1](sase-6k.1.md) ✓ · ⧖ 2026-07-17
- **Blocks:** [sase-6k.4](sase-6k.4.md) ✓ · ⧖ 2026-07-17
- **Blocks:** [sase-6k.5](sase-6k.5.md) ✓ · ⧖ 2026-07-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6k.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6k.3/README.md) | [sase-6k.3](sase-6k.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7ccc468`](https://github.com/sase-org/sase/commit/7ccc4688c393478423072db4d7d045ed0f869b19) | feat(telemetry)!: replace Prometheus ingestion with local storage (sase-6k.3) | [sase-6k.3](sase-6k.3.md) | 2026-07-17 12:53:13 EDT |
