# Bead: sase-6c.3 — Take the artifact-index schema rebuild off the startup-critical path

[Bead Pages](../README.md) / [sase-6c](README.md) / sase-6c.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6c.3`
**Created:** 2026-07-16 11:13:29 EDT
**Plan:** [202607/tui\_pump\_stalls\_and\_startup.md](https://github.com/sase-org/sase--plans/blob/main/202607/tui_pump_stalls_and_startup.md)

## Description

Phase `startup` in approved epic plan `sase/repos/plans/202607/tui_pump_stalls_and_startup.md`.

## Notes

[2026-07-16T15:37:43Z · bryanbugyi34@gmail.com] COMMIT: b62afaf94

[2026-07-30T21:58:03Z · bryanbugyi34@gmail.com] [2026-07-16T15:34:52Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented metadata-only stale-schema detection, bounded first-load index bypass, post-paint background rebuild with reliable indexed follow-up refresh, and deferral of startup index consumers/maintenance until rebuild completion. Existing diff_has_real_edits cache already satisfied the design and was preserved. Temp-index measurement: stale-schema time before first result dropped from 4.692s (3.464s rebuild + 1.229s load) to 0.914s bounded first paint; rebuild/follow-up completed afterward. Verification: 49 focused tests passed and just check passed.

## Dependencies

- **Blocks:** [sase-6c.5](sase-6c.5.md) ✓ · ⧖ 2026-07-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6c.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6c.3/README.md) | [sase-6c.3](sase-6c.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f463941`](https://github.com/sase-org/sase/commit/f4639414a457e969e369078eedd71970f5402f98) | perf(tui): move stale index rebuild off startup path (sase-6c.3) | [sase-6c.3](sase-6c.3.md) | 2026-07-16 11:37:49 EDT |
