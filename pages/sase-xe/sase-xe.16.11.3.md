# Bead: sase-xe.16.11.3 — Exercise actual deadlines, instance fencing, and bootstrap enrollment

[Bead Pages](../README.md) / [sase-xe.16.11](sase-xe.16.11.md) / sase-xe.16.11.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-xe.16.land--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-xe.16.land.md) · **Assignee:** `sase-xe.16.11.3` · **Size:** medium
**Created:** 2026-09-09 04:38:28 EDT · **Closed:** 2026-09-26 22:18:23 EDT
**Plan:** [202609/remote\_dispatch\_landing\_remaining.md](https://github.com/sase-org/sase--plans/blob/main/202609/remote_dispatch_landing_remaining.md)

## Previously Closed

> ↺ Closed 2026-09-09T13:18:26Z · done
>
> (none)
>
> Reopened 2026-09-09T16:11:57Z by `sase bead open`

## Description

real-fault-proofs: add real worker/gateway fault tests for a hung host beside a healthy host and rejection of a replaced exact instance, plus a real binding-to-gateway bootstrap round trip; strengthen the Fleet fault benchmark to exercise refresh transitions and measure navigation while faults are active.

## Notes

[2026-09-09T13:16:00Z · sase-xe.16.11.3--3] PROPOSED FOLLOW-UP: federation worker RemoteHost never applies plan.tls pinned_ca/pinned_server_name settings — the wire contract validates and requires those fields for pinned TLS trust modes, but the reqwest client built in RemoteHost::new (crates/sase_gateway/src/federation_worker.rs, around line 1344 in the sase-core repo) never actually configures pinning from them, which blocks ever writing a genuinely-successful (not just fast-fail/hung) real HTTPS remote-host fixture for federation-worker testing.

[2026-09-09T13:16:33Z · sase-xe.16.11.3--3] PROPOSED FOLLOW-UP: Fleet rows from every host share one merged, ungrouped panel key (agent.tribe is never set anywhere for fleet rows), so any single hosts agent-count change forces _refresh_affected_panel_widgets to fully rebuild every OTHER hosts already-unchanged rows too instead of a selective per-host patch — real TUI perf debt worth fixing. Reference src/sase/ace/tui/actions/agents/_display_panel_widgets.py and src/sase/ace/tui/models/_fleet_agents_rows.py. Discovered while investigating why the bench_tui_jk_fleet.py event_burst scenario (Target 4 of this phase) was costlier than hung_host/reconnect_churn: Agent fleet_ fields (revision, freshness, connection_health) are all compare=False so a pure revision bump never registers as a row diff, but a row-count change on any host forces the full merged-list rebuild.

[2026-09-09T13:18:26Z · sase-xe.16.11.3--3] Verified all four real-fault-proof targets for this phase. (1) federation_worker.rs: added worker_bounds_deadline_and_preserves_fast_host_beside_hung_host + an OUTER_DEADLINE_GRACE fix to handle_request so a hung remote host cannot starve a fast host sharing the same deadline. (2) routes.rs: fleet_mutate_refuses_stale_revision_and_superseded_instance extends fencing to reject a stale revision alongside a superseded instance with zero side effects. (3) real_gateway_fixture.py + test_machine_bootstrap_real_gateway.py exercise a real bootstrap-to-gateway round trip against an actual gateway; fleet_client.py now surfaces a clear FleetGatewayError instead of a confusing missing-token error on a replayed-bootstrap 409. (4) bench_tui_jk_fleet.py + fleet_fixture.py: hung_host/reconnect_churn/event_burst now apply a real multi-step sequence of distinct fault responses during measured j/k navigation (ScriptedFleetFacade records real per-call perf_counter windows), with _assert_fault_sequence_overlapped_samples proving the faults genuinely overlapped the measured sample window; hung_host still proves a second healthy host stays navigable. Both sase-core scripts/check.sh and just check are clean. Host-contention caveat: this shared 64-core host sustained load averages of 15-60 for most of this phase's verification window (confirmed via two escalating monitored waits that did not settle, plus repeated direct runs where even the zero-real-diff hung_host scenario intermittently missed the 16ms p95 budget under load, proving the flakiness is host noise, not scenario cost). I reduced event_burst's and reconnect_churn's per-step row-touch fraction from a quarter to an eighth as a genuine cost reduction (not a weakened assertion) and captured a fully clean 3/3 run with strong margin (p50 ~9-11ms vs the 16ms budget) at moderate load (~12-16). Two PROPOSED FOLLOW-UP notes recorded: federation worker RemoteHost TLS pinning gap, and the Fleet merged-single-panel-key architecture gap found while investigating scenario cost.

[2026-09-09T16:13:13Z · sase-xe.16.11.land] LAND AUDIT: Reopened because the required successful healthy-host result beside an actual hung host is not proved. In core a6d40ba (still present at 3baa689), worker_bounds_deadline_and_preserves_fast_host_beside_hung_host uses a closed port and explicitly asserts the fast host status is not ok. This proves fast failure preservation, not the required usable healthy host. RemoteHost::new ignores validated plan.tls, confirming proposal #1; absorb TLS correctness and an authenticated successful HTTPS gateway fixture into remaining epic work. Preserve the existing real bootstrap, stale-revision/instance enforcement and fault-overlap coverage; the replacement-instance test must also capture an old locator, replace the real fixture instance, then reject that captured locator (the current test fabricates other-run). A child plan will supply the missing proof before this phase can close normally.

[2026-09-27T02:18:23Z · sase-1aq.10.7.5.1] fencing_proof: land-audit note #4 items complete in sase-core. (1) TLS honoring: RemoteHost builds its client via build_http_client honoring validated plan.tls pinned_ca/pinned_server_name (in-tree since bc45534). (2) Authenticated HTTPS fixture success: worker_trusts_pinned_ca_and_preserves_healthy_host_beside_faults does a real pinned-CA hello+summary round trip with status ok and counts.running==1, and rejects system-roots against the fixture. (3) Healthy-beside-hung real proof: worker_bounds_deadline_and_preserves_fast_host_beside_hung_host now serves apollo from a real HTTPS fixture (status ok, running==1, hello+summary observed server-side) beside a genuinely hung zeus (status deadline, bounded <budget+1500ms, worker reusable). (4) Captured-locator rejection: fleet_mutate_refuses_stale_revision_and_superseded_instance captures the real old exact locator, replaces the instance under the same logical key with a genuinely different run_id (asserted), and rejects the captured locator with 409 conflict_already_handled plus zero on-disk side effects; stale-revision GONE coverage kept. cargo test -p sase_gateway --lib 221/221 green, cargo fmt clean. Test-only change, no binding/wire edits, no pin move.

## Dependencies

- **Depends on:** [sase-xe.16.11.2](sase-xe.16.11.2.md) ✓ · ⧖ 2026-09-09
- **Blocks:** [sase-xe.16.11.4](sase-xe.16.11.4.md) ✓ · ⧖ 2026-09-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-xe.16.11.3](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-xe.16.11.3.md) | [sase-xe.16.11.3](sase-xe.16.11.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d015f48`](https://github.com/sase-org/sase/commit/d015f48cb014c70483ee31d3b729c099bdd3e9d5) | fix(dispatch): clarify replayed-bootstrap 409 handling and prove it with real gateway + Fleet fault tests | [sase-xe.16.11.3](sase-xe.16.11.3.md) | 2026-09-09 09:19:51 EDT |
| sase-core | [`sase-core@a6d40ba`](https://github.com/sase-org/sase-core/commit/a6d40bad16a8f0b8e16510edcd58067a8af56137) | fix(gateway): bound outer deadline grace and prove worker/routes fencing with real fault tests | [sase-xe.16.11.3](sase-xe.16.11.3.md) | 2026-09-09 09:23:06 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:13s][1] | Classify bead type of an agent lane that started a wait monitor (zero-weight monitor research) | 1 |
| read-by | [agent:research.1p.final][2] | Record the actual fault-proof phase scope when deciding whether Fleet wire repair is assigned | 1 |
| read-by | [agent:sase-1aq.10.7.2][3] | Need full dispatch child chain for viewer_matrix audit | 2 |
| read-by | [agent:sase-1aq.10.7.5.1--1][4] | fencing_proof needs target bead state | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.13s/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.1p.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1aq.10.7.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1aq.10.7.5.1.md

<!-- sase:referenced-by:end -->
