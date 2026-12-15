# Bead: sase-6k.6 — Grafana and monitoring stack removal

[Bead Pages](../README.md) / [sase-6k](README.md) / sase-6k.6

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6k.6`
**Created:** 2026-07-17 11:26:00 EDT
**Plan:** [202607/telemetry\_inhouse\_graphs.md](https://github.com/sase-org/sase--plans/blob/main/202607/telemetry_inhouse_graphs.md)

## Description

'Grafana and monitoring stack removal' section: delete the bundled Docker/Grafana/Prometheus stack, export-config, and the pushgateway chop script; rewrite docs/telemetry.md and sweep the repo for stale references.

## Notes

[2026-07-17T18:54:55Z · bryanbugyi34@gmail.com] COMMIT: 766ed7fa6

[2026-07-30T22:02:16Z · bryanbugyi34@gmail.com] [2026-07-17T18:51:11Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Removed the bundled external monitoring assets, export-config command, stale-group cleanup script/runtime, and stale transport terminology; rewrote telemetry/config/CLI docs for the local store and Admin Center; just check passes.

## Dependencies

- **Depends on:** [sase-6k.4](sase-6k.4.md) ✓ · ⧖ 2026-07-17
- **Depends on:** [sase-6k.5](sase-6k.5.md) ✓ · ⧖ 2026-07-17
- **Blocks:** [sase-6k.7](sase-6k.7.md) ✓ · ⧖ 2026-07-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6k.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6k.6/README.md) | [sase-6k.6](sase-6k.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`55df5a7`](https://github.com/sase-org/sase/commit/55df5a75baa7004e4c04902b4256b3e08d4c4f2e) | feat(telemetry)!: remove bundled monitoring stack (sase-6k.6) | [sase-6k.6](sase-6k.6.md) | 2026-07-17 14:55:05 EDT |
