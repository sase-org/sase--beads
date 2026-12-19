# Bead: sase-1yx.10.1.1 — sase-core · pending gate identity on host\_completion and safe versioned gateway gate answers

[Bead Pages](../README.md) / [sase-1yx.10.1](sase-1yx.10.1.md) / sase-1yx.10.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.10.md) · **Assignee:** `sase-1yx.10.1.1` · **Size:** medium
**Created:** 2026-12-19 00:45:56 EST · **Closed:** 2026-12-19 01:36:45 EST
**Plan:** [202612/bob\_loop\_epic5\_delight.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic5_delight.md)

## Description

core-gateway: extend HostCompletionWire with pending_gate_id and pending_notification_id when verdict is needs_you; expose gate_id, gate_version, and UserQuestion items on MobileActionDetailWire; add expected_gate_id, expected_version, and idempotency_key to mobile gate and question action wires; implement durable locked double-tap idempotency in sase_gateway; regenerate mobile_api_v1.json and prove all gateway safety cases with unit and HTTP listener tests.

## Notes

[2026-12-19T06:36:34Z · sase-1yx.10.1.1] PROPOSED FOLLOW-UP: sase-core just check has 13 pre-existing federation_worker SUN_LEN socket-path failures (path must be shorter than SUN_LEN under long /tmp/agent-tmp workspace) unrelated to core-gateway touched surfaces; full gate otherwise 255 passed

[2026-12-19T06:36:45Z · sase-1yx.10.1.1] core-gateway done: HostCompletionWire pending_gate_id/notification_id for needs_you gate turns; MobileActionDetailWire gate_id/gate_version plus bounded UserQuestion items; expected_gate_id/expected_version/idempotency_key on gate/question wires (schema 6, 1..=6 accepted); durable locked ActionIdempotencyStore with double-tap replay/conflict/in-flight handling; contract and mobile_api_v1.json regenerated. Verified: fast clean; sase_core host_completion 11 passed; sase_core mobile 45 passed; sase_gateway notification_handlers 30 passed; full sase-core just check 255 passed with 13 pre-existing federation_worker SUN_LEN socket-path failures only (recorded as PROPOSED FOLLOW-UP). Epic-symbols: none.

## Dependencies

- **Blocks:** [sase-1yx.10.1.3](sase-1yx.10.1.3.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [sase-1yx.10.1.6](sase-1yx.10.1.6.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.10.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.10.1.1.md) | [sase-1yx.10.1.1](sase-1yx.10.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@6c288c2`](https://github.com/sase-org/sase-core/commit/6c288c2a34b5aed9e8e7f567f23214cfbc990e3d) | feat(core-gateway): pending gate identity and safe versioned gateway gate answers | [sase-1yx.10.1.1](sase-1yx.10.1.1.md) | 2026-12-19 01:37:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.10.1.7.1.1][1] | Check how previous sase-core phase handled check and close notes | 1 |
| read-by | [agent:sase-1yx.10.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.7.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.land/README.md

<!-- sase:referenced-by:end -->
