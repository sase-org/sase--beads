# Bead: sase-1yx.10.1.3 — sase · HostCompletion gate fields, version-checked mobile bridge, and core pin bump

[Bead Pages](../README.md) / [sase-1yx.10.1](sase-1yx.10.1.md) / sase-1yx.10.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.10.md) · **Assignee:** `sase-1yx.10.1.3` · **Size:** medium
**Created:** 2026-12-19 00:45:57 EST
**Plan:** [202612/bob\_loop\_epic5\_delight.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic5_delight.md)

## Description

sase-bridge-adapters: bump sase-core-revision.txt past core-gateway; surface pending_gate_id and pending_notification_id on sase.agent.host_completion.HostCompletion; update mobile notification bridge to schema_version 6, verify expected_gate_id and expected_version before executing gate or question actions (returning gone_stale on mismatch), refuse requires_tty options on mobile, and prove all preconditions with tests.

## Dependencies

- **Depends on:** [sase-1yx.10.1.1](sase-1yx.10.1.1.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [sase-1yx.10.1.4](sase-1yx.10.1.4.md) ◐ · ⧖ 2026-12-19
- **Blocks:** [sase-1yx.10.1.7](sase-1yx.10.1.7.md) ◐ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.10.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.3/README.md) | [sase-1yx.10.1.3](sase-1yx.10.1.3.md) | 0 |
