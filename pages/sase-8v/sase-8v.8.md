# Bead: sase-8v.8 — Incoming-only badge, cached comprehensive update, and Updates-tab sync

[Bead Pages](../README.md) / [sase-8v](README.md) / sase-8v.8

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8v.8` · **Size:** medium
**Created:** 2026-07-23 12:59:21 EDT
**Plan:** [202607/global\_agent\_hoods.md](https://github.com/sase-org/sase--plans/blob/main/202607/global_agent_hoods.md)

## Description

Make the badge and indicator click foreign-update-only, make ,U consume its captured cache without fetching, and add a tracked Updates-tab a action for full synchronization of all enabled projects.

## Notes

[2026-07-24T21:44:02Z · bryanbugyi34@gmail.com] COMMIT: 444ae0b58

[2026-07-30T22:13:50Z · bryanbugyi34@gmail.com] [2026-07-24T21:42:52Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented foreign-cache-only ACE badge and click integration, immutable cached agents capture/execution for ,U, and Updates-tab a full sync with shared tracked-task scope, post-sync refresh, help/hints, tests, and refreshed PNG goldens. Verified with just check and just test-visual.

## Dependencies

- **Blocks:** [sase-8v.10](sase-8v.10.md) ✓ · ⧖ 2026-07-23
- **Depends on:** [sase-8v.6](sase-8v.6.md) ✓ · ⧖ 2026-07-23
- **Depends on:** [sase-8v.7](sase-8v.7.md) ✓ · ⧖ 2026-07-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8v.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8v.8/README.md) | [sase-8v.8](sase-8v.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`906690b`](https://github.com/sase-org/sase/commit/906690b506d82c39c7b970a30293fe580fda94ca) | feat(ace): separate cached agent updates from full sync (sase-8v.8) | [sase-8v.8](sase-8v.8.md) | 2026-07-24 17:44:06 EDT |
