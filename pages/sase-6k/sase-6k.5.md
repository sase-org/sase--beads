# Bead: sase-6k.5 — Admin Center Telemetry tab

[Bead Pages](../README.md) / [sase-6k](README.md) / sase-6k.5

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6k.5`
**Created:** 2026-07-17 11:25:55 EDT
**Plan:** [202607/telemetry\_inhouse\_graphs.md](https://github.com/sase-org/sase--plans/blob/main/202607/telemetry_inhouse_graphs.md)

## Description

'Admin Center Telemetry tab' section: add a seventh Telemetry tab to the Admin Center with stat tiles, agent-focused charts, range and subsystem switching, worker-based loading, and PNG snapshot coverage.

## Notes

[2026-07-17T18:08:23Z · bryanbugyi34@gmail.com] COMMIT: 24b65eba0

[2026-07-30T22:02:12Z · bryanbugyi34@gmail.com] [2026-07-17T18:03:27Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented the Admin Center Telemetry tab with lazy worker-backed local-store loading, stat tiles, eight subsystem chart sets, time-range/subsystem controls, visibility-gated refresh, command/help integration, unit coverage, and loading/empty/populated PNG snapshots. Full just check passes.

## Dependencies

- **Depends on:** [sase-6k.2](sase-6k.2.md) ✓ · ⧖ 2026-07-17
- **Depends on:** [sase-6k.3](sase-6k.3.md) ✓ · ⧖ 2026-07-17
- **Blocks:** [sase-6k.6](sase-6k.6.md) ✓ · ⧖ 2026-07-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6k.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6k.5/README.md) | [sase-6k.5](sase-6k.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`79f0a1b`](https://github.com/sase-org/sase/commit/79f0a1b4730c5d2b0d5ce04748abbfe9f63c4d8a) | feat(tui): add Admin Center telemetry dashboard (sase-6k.5) | [sase-6k.5](sase-6k.5.md) | 2026-07-17 14:08:30 EDT |
