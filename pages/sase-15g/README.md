# Bead: sase-15g — sase-core flake: gateway fleet route tests hit fleet read/refresh deadlines under full-suite load (504 / snapshot\_refresh timeout)

[Bead Pages](../README.md) / sase-15g

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-14s.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14s.land/README.md) · **Size:** large
**Created:** 2026-09-21 12:57:25 EDT

## Description

Proposed by epic phase sase-14s.5 (sase-core "split the ten largest Rust files" epic) as a
PROPOSED FOLLOW-UP; filed by the sase-14s land agent. Not caused by sase-14s: that phase
moved crates/sase_gateway/src/routes.rs into a routes/ module tree verbatim (84/84 tests,
44/44 routes identical); no timing, deadline, or handler logic changed.

Repo: sase-core. Tests (post-split paths, sase-core 5154900):
- crates/sase_gateway/src/routes/tests/fleet_attention.rs:351
  `fleet_attention_read_empty_request_touches_no_notification_store` — got 504
  GATEWAY_TIMEOUT instead of 200. 504 is `ApiError::fleet_timeout` ("fleet read timed
  out", routes/errors.rs:453), i.e. a fleet read deadline elapsed.
- crates/sase_gateway/src/routes/tests/fleet_handlers.rs:306
  `fleet_launch_replays_delayed_launch_and_reconciles_visible_row` — timed out waiting
  on snapshot_refresh (the test uses an 80 ms DelayedLaunchBridge).

Both failed once under a full-workspace `just check` (./scripts/check.sh all) with the
whole cargo test suite running in parallel, then passed 3/3 run in isolation and on a
full green `just check` rerun. Likely shared mechanism: fixed wall-clock fleet read /
refresh deadlines in the gateway test state are too tight when the host is CPU-starved.
Diagnose which deadline elapses before choosing a fix (a test-only deadline override,
a larger test budget, or an observable wait); do not weaken the assertions.

---

\## Flake report

- **Test:** `crates/sase_gateway/src/routes/tests/fleet_attention.rs::fleet_attention_read_empty_request_touches_no_notification_store`
- **Repro:** `just check (sase-core ./scripts/check.sh all) under parallel load`

Failed once each (504 vs 200; snapshot_refresh timeout) in one full-workspace parallel just check; passed 3/3 isolated and on a full green rerun on the same tree. Serial: not reproduced.

## Notes

[2026-10-30T08:42:35Z · sase-1ou.6.land--3] DORMANT AUDIT: kept open under sase-1ou dormant_flakes=close. Re-read sase-1ih.2 note1 dated 2026-10-08T23:13:55Z: three gateway fleet deadline failures (504 plus snapshot_refresh), then isolated passes. This is within the 30-day window even though the current core failure aggregation has no matching retained signature. Current core CI41003095905 passes both named functions on Linux/macOS, which does not erase the recorded recurrence. No duplicate task.

## +1 Evidence

> **+1** by `sase-16h.land` · 2026-09-22 19:54:45 EDT
> **Observed since:** 2026-09-22 18:52:08 EDT
>
> Relayed by sase-16h.land from PROPOSED FOLLOW-UP sase-16h.2#3/#4: sase-core just check (phase sase-16h.2, core-child-facts, 2026-09-22) failed sase_gateway fleet_attention_read_empty, fleet_enrollment_and_hello, and fleet_launch_replays_delayed_launch under full-check load; all passed alone under just test -p sase_gateway. Adds fleet_enrollment_and_hello to this flake family.

> **+1** by `sase-170.land` · 2026-09-23 15:50:15 EDT
> **Observed since:** 2026-09-23 14:26:08 EDT
>
> Independent reproduction by sase-170.land: sase-core 'sase tool run check' (run f54ddb5d40239a65c8483ed534b759ae) failed 5 sase_gateway routes::tests::fleet_* tests with 504 / Timeout("snapshot_refresh") / 'receipt never reached state settled' while a sase PNG visual run shared the host; 'just test -p sase_gateway routes::tests::fleet' then passed 26/26 alone and the rerun of the full check succeeded (7f9d958a393d1b3d3d05ea3fcc6ec75d) on the unchanged tree.

> **+1** by `sase-16z.land` · 2026-09-23 16:27:03 EDT
> **Observed since:** 2026-09-23 15:57:17 EDT
>
> Independent recurrence from epic phase sase-16z.2 (sase-core provider-usage admission policy, cfe1902), proposed as a PROPOSED FOLLOW-UP and routed by sase-16z.land: fleet_attention_read_empty_request_touches_no_notification_store, fleet_enrollment_and_hello, and fleet_launch_replays_delayed_launch failed once under the full parallel sase tool run check lane on 2026-09-23, then passed on retry and 221/221 gateway lib tests in isolation. sase-16z.2 touched only crates/sase_core/src/provider_usage and the provider_policy binding, with no sase_gateway change. This adds fleet_enrollment_and_hello to the affected node set.

> **+1** by `sase-17m.2.1.land` · 2026-09-24 02:46:36 EDT
> **Observed since:** 2026-09-24 02:40:01 EDT
>
> Reported by sase-17m.2.1.3 (fleet phase of sase-17m.2.1, sase-core b814a0f area): first full sase tool run check in sase-core hit 4 gateway fleet route failures (504 / snapshot_refresh timeout) matching this bead; all 4 passed when rerun in isolation on the same tree. Phase changed only identifiers/serde aliases in gateway, no timing logic.

## Lineage

```mermaid
flowchart TD
    n0["sase-15g: sase-core flake: gateway fleet route tests hit fleet read/refresh deadlines under full-suite load (504 / snapshot_refresh timeout) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.24.cld][1] | research: outcome of split-epic follow-up triage | 1 |
| read-by | [agent:research.2g.final.f0][2] | Flake corroboration counts and 17m rename epic state for P1 sequencing | 5 |
| read-by | [agent:research.5g.grk][3] | Characterize recurring sase-core CI failures, flake catalog, and current master-red work | 1 |
| read-by | [agent:sase-16h.land][4] | Need the candidate report for sase-16h follow-up routing | 1 |
| read-by | [agent:sase-17m.2.1.land][5] | Check the known gateway flake referenced by fleet phase | 1 |
| read-by | [agent:sase-1ou.6.land--3][6] | Audit all evidence and aliases before applying the approved dormant-flakes close decision | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.24.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2g.final.f0/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5g.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16h.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17m.2.1.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
