# Bead: sase-1yx.4.1.3 — sase-bob · dispatch config, athena ledger, bob task type, strict routing and exposure

[Bead Pages](../README.md) / [sase-1yx.4.1](sase-1yx.4.1.md) / sase-1yx.4.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) · **Assignee:** `sase-1yx.4.1.3` · **Size:** medium
**Created:** 2026-12-15 16:20:17 EST · **Closed:** 2026-12-15 19:06:39 EST
**Plan:** [202612/bob\_loop\_epic2\_dispatch.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic2_dispatch.md)

## Description

bridge-ledger: add default-off dispatch config keys, the sqlite request ledger with durable New York-day budgets, the `bob` task type through sase_task_types, ambiguity-refusing routing, and fail-closed exposure checks.

## Notes

[2026-12-16T00:06:24Z · sase-1yx.4.1.3] HANDOFF (bridge-intake/draft/gate/harvest): sase-bob now has bob_sase.ledger (states/schema/rows/store). Use `with open_ledger(env, clock=...) as ledger:` (LedgerBusyError.code == "busy" for a second tick). Intake API: ledger.observe(ObservedLine(locator, occurrence, residence, intent_digest)) -> Observation(.is_steady(settle_seconds)); transition_observation(id, expect=, to=, reason=, locator=, occurrence=, block_id=) (anchored re-keys to path#^id); forget_unseen(tick_start); take_baseline(lines)/baseline()/drop_baseline(keys); reserve(obs_id, destination=, visibility=, fingerprint=request_fingerprint(...), daily_cap=, supersedes=<terminal request_id on explicit re-tag>) -> Reservation(request, created) (raises BudgetExhaustedError / DigestCollisionError, ledger unchanged); transition(request_id, expect=, to=, reason=, bead_id=, gate_request_id=) with held_from/launch_attempts/failure_count kept automatically; live_requests_matching(residence, intent_digest); claim_notification(key); trip/clear_trip/active_trip. Routing: scan.route_request (ambiguous_route), Route.destination -> Destination(key, name), scan.qualify_exposure, scan.recheck_destination (destination_changed). Task type: bob_sase.task_types.task_type_spec()/bob_task_fields(request_digest=, generation=); BOB_DEFAULT_SIZE=medium. Behaviour change: store_unknown now holds even for public_ok projects (scan message updated). Docs: sase-bob docs/dispatch.md.

[2026-12-16T00:06:39Z · sase-1yx.4.1.3] bridge-ledger landed in sase-bob (inert): default-off bob_sase.dispatch_ok / private_sources / dispatch.* keys in default_config.yml + config.KNOWN_KEYS/DISPATCH_KEYS (per-key validation, did-you-mean, docs/dispatch.md, status row); sqlite ledger at state_dir()/dispatch.sqlite (WAL, synchronous FULL, PRAGMA user_version migrations, newer-schema refusal) behind a non-blocking flock on dispatch.lock (busy); tables observations, baseline, requests, budget (America/New_York day), notifications, trips; typed state machine with CAS transitions (illegal raise, stale raise); `bob` task type via sase_task_types entry point (agent_creatable false, default_size medium, triage.min_plus_ones 0, fields request_digest/mode=direct/generation); routing refuses ambiguous_route by display name and returns a persisted Destination + recheck_destination; qualify_exposure (not_dispatchable, store_unknown holds incl. expired cache with failed refresh, private_source subtree, public_store); scan --dry-run reports the new reasons, schema_version 1. Verified: `sase tool run check` in sase-bob passed (run e473c51f, 415 tests, coverage 98.36%, ruff + mypy --strict clean); contract tests prove the installed sase accepts the spec, discovers `bob` from sase-bob, validates bridge fields and refuses agent creates; tests cover migrations, every legal/illegal transition, a concurrent second-process locker getting busy, NY-day rollover across both 2026 DST changes and a midnight restart (no double debit), and every routing/exposure case.

## Dependencies

- **Blocks:** [sase-1yx.4.1.7](sase-1yx.4.1.7.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.4.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.3/README.md) | [sase-1yx.4.1.3](sase-1yx.4.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@ff8aa0a`](https://github.com/bobs-org/sase-bob/commit/ff8aa0a9b7662afae23d42da11c2deb75b9607d6) | feat(dispatch): add the inert dispatch ledger, bob task type, and strict routing | [sase-1yx.4.1.3](sase-1yx.4.1.3.md) | 2026-12-15 19:08:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.4.1.10][1] | Build on bridge-draft, bridge-intake and bridge-ledger notes for the launch-gate phase | 1 |
| read-by | [agent:sase-1yx.4.1.3][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yx.4.1.4][3] | Check sibling phase status and bob-anchor notes to build on | 1 |
| read-by | [agent:sase-1yx.4.1.8][4] | Need notes from bridge-intake, bob-claim and bridge-ledger phases that bridge-draft builds on | 1 |
| read-by | [agent:sase-1yx.4.1.land][5] | Need the child scope and notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.10/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.8/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md

<!-- sase:referenced-by:end -->
