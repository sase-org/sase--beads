# Bead: sase-1wg — sase-core flake: tool\_run\_show\_releases\_gil\_while\_waiting exceeds its 100ms GIL wait assertion under load

[Bead Pages](../README.md) / sase-1wg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1we.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1we.land.md) · **Size:** large
**Created:** 2026-12-02 12:06:49 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1p6][1] | Adjacent SQLite contention family; this GIL timing assertion is outside its closed store-budget fix |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1p6/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1we.1 note #1 while landing project commit pace. In sase-core crates/sase_core_py/src/telemetry/timeout_tests.rs the test starts a SQLite-blocked show thread, sleeps 30ms, then times Python::with_gil and requires less than 100ms. It was introduced by 6d11122e (sase-1ou), whose epic is closed. Investigate concurrent GIL contention and scheduler effects and use a synchronization-based oracle that still detects a binding holding the GIL during SQLite wait; do not merely weaken the threshold. Existing sase-1p6 is not a semantic duplicate: its closed fix covers different SQLite contention nodes and 250ms store budgets, not this GIL assertion. Task search across all statuses and types, last-week sweep, and active-epic review found no duplicate or causal active owner.

---

\## Flake report

- **Test:** `telemetry::timeout_tests::tool_run_show_releases_gil_while_waiting`
- **Repro:** `sase tool run check (from the opened sase-core checkout)`

Phase sase-1we.1 note #1, 2026-12-02: one loaded check failure at gil_wait=101.19ms against 100ms; one immediate isolated rerun passed in 0.08s on the unchanged tree. Observed failure rate 1/2 reported runs; not reproduced serially. The lander inspected the actual test and its history but did not reproduce the flake independently.

## Lineage

```mermaid
flowchart TD
    n0["sase-1wg: sase-core flake: tool_run_show_releases_gil_while_waiting exceeds its 100ms GIL wait assertion under load [ready]"]
```
