# Bead: sase-1vi — macOS rust-checks leg 6-10x slower than Linux and still growing

[Bead Pages](../README.md) / sase-1vi

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1gt--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1gt.md) · **Size:** large
**Created:** 2026-11-26 14:50:48 EST

## Description

\## Bug

- **Location:** `sase-core:.github/workflows/ci.yml` `rust-checks` (macos-latest leg)

The macOS `rust-checks` leg has grown 6-10x slower than Linux despite full rust-cache hits, and keeps growing. Successful-run durations over the last 400 CI runs (minutes):

| Period | p50 | p95 | max |
| --- | --- | --- | --- |
| October | 27 | 36 | 41 |
| Nov 1-15 | 33 | 48 | 78 |
| Nov 16+ | 51 | 61 | 61 |

Linux stays at about 7 minutes. Queue time is only seconds to 5 minutes; the time is spent compiling the workspace crates. `sase_core` check takes 9m10s on macOS versus 59s on Linux, and the test-profile build takes 34m versus 4m. The release-cut wait-budget fix (130-min pass budget, 270-min merge job) papers over this but does not tune the leg.

Hypothesis to measure: memory pressure on the 3-vCPU / 7 GB arm64 runner when `--all-targets` compiles `sase_core`'s lib and lib-test concurrently. Possible levers: `CARGO_BUILD_JOBS`, debuginfo level, and where clippy runs. Keep the macOS signal; the ci.yml cost note already says not to drop it.

---

\## Bug

- **Location:** `sase-core:.github/workflows/ci.yml rust-checks (macos-latest)`

Compare rust-checks durations: Linux ~7 min vs macOS p50 27 (Oct) -> 33 (Nov 1-15) -> 51 (Nov 16+); sase_core check 9m10s macOS vs 59s Linux with full cache hits.

Slow macOS pass starves the daily sase-core release cut and blocks the sase release train (core_cut_red, core_lag); the wait-budget fix only buys headroom.

## Lineage

```mermaid
flowchart TD
    n0["sase-1vi: macOS rust-checks leg 6-10x slower than Linux and still growing [ready]"]
```
