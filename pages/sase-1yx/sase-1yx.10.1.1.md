# Bead: sase-1yx.10.1.1 — sase-core · pending gate identity on host\_completion and safe versioned gateway gate answers

[Bead Pages](../README.md) / [sase-1yx.10.1](sase-1yx.10.1.md) / sase-1yx.10.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.10.md) · **Assignee:** `sase-1yx.10.1.1` · **Size:** medium
**Created:** 2026-12-19 00:45:56 EST
**Plan:** [202612/bob\_loop\_epic5\_delight.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic5_delight.md)

## Description

core-gateway: extend HostCompletionWire with pending_gate_id and pending_notification_id when verdict is needs_you; expose gate_id, gate_version, and UserQuestion items on MobileActionDetailWire; add expected_gate_id, expected_version, and idempotency_key to mobile gate and question action wires; implement durable locked double-tap idempotency in sase_gateway; regenerate mobile_api_v1.json and prove all gateway safety cases with unit and HTTP listener tests.

## Dependencies

- **Blocks:** [sase-1yx.10.1.3](sase-1yx.10.1.3.md) ◐ · ⧖ 2026-12-19
- **Blocks:** [sase-1yx.10.1.6](sase-1yx.10.1.6.md) ◐ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.10.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.1/README.md) | [sase-1yx.10.1.1](sase-1yx.10.1.1.md) | 0 |
