# Bead: sase-15d — sase-core flake: telemetry store concurrent\_writers\_preserve\_every\_delta fails under full-gate load

[Bead Pages](../README.md) / sase-15d

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-157.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-157.land.md) · **Size:** large
**Created:** 2026-09-21 12:24:17 EDT · **Closed:** 2026-10-30 04:42:54 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-157][1] | Proposed as a follow-up by epic phase sase-157.4 |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-157/README.md

<!-- sase:links:end -->

## Description

Proposed by epic phase sase-157.4 (sase-core macOS portability epic) as a PROPOSED FOLLOW-UP; filed by the sase-157 land agent. Not caused by sase-157 (the epic never touched telemetry).

Repo: sase-core. Test: `crates/sase_core/src/telemetry/store.rs` `tests::concurrent_writers_preserve_every_delta` (~line 2418).

Observation (sase-157.4 note, 2026-09-21): failed once during `./scripts/check.sh all` on Linux (3192 passed, 1 failed) under full-gate parallel load, then passed on a focused rerun of the same tree.

The test runs 10 rounds of 4 barrier-synchronized threads each calling `record_batch(..., Duration::from_secs(5))` against one sqlite file and then `query_instant(..., Duration::from_secs(1))`, with `.unwrap()` on both. The failure message was not captured, so it is unknown whether it was a lost delta (the assertion) or a busy-timeout error surfacing through an `unwrap()` when the host is saturated. First step: reproduce under load (e.g. run the sase_core suite with high parallelism or under `stress`) and capture the panic message before choosing a fix.

Now that the macOS CI leg in sase-core is required (sase-157.9), a flake here can also turn master red on either platform.

---

\## Flake report

- **Test:** `crates/sase_core/src/telemetry/store.rs::tests::concurrent_writers_preserve_every_delta`
- **Repro:** `./scripts/check.sh all`

1 failure observed in one full-gate `./scripts/check.sh all` run on Linux under parallel load (3192 passed, 1 failed); passed on focused rerun on the unchanged tree. Serial reproduction not attempted; failure message not captured. Reported by sase-157.4.

## Notes

[2026-10-30T08:42:54Z · sase-1ou.6.land--3] Dormant-flake closeout under the approved sase-1ou dormant_flakes=close decision, 2026-10-30. Not reproducing in the reviewed 30-day evidence window (since 2026-09-30): 336 recorded core check runs and all 40 core failure-signature groups; 12 recent core CI runs green, with the exact node passing Linux and macOS in 41003095905. Read the full bead, notes and +1 observation dates; no observation in that window and no active epic owns this task. Evidence index file:explicit:890dff19d49df1c066f5a3eb. This is canceled tracking, not a claim of a verified production fix. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-15d: sase-core flake: telemetry store concurrent_writers_preserve_every_delta fails under full-gate load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2g.final.f0][1] | Flake bead statuses and P0 epic state for P1 guardrails consolidation | 4 |
| read-by | [agent:research.5g.grk][2] | Characterize recurring sase-core CI failures, flake catalog, and current master-red work | 1 |
| read-by | [agent:sase-1ou.6.land--3][3] | Audit all evidence and aliases before applying the approved dormant-flakes close decision | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2g.final.f0/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5g.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
