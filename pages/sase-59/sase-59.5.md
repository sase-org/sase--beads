# Bead: sase-59.5 — Phase 5 — Update actions (single + all)

[Bead Pages](../README.md) / [sase-59](README.md) / sase-59.5

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-59.5`
**Created:** 2026-06-26 09:40:56 EDT · **Closed:** 2026-06-26 11:44:19 EDT
**Plan:** [202606/plugins\_tab.md](https://github.com/sase-org/sase--plans/blob/main/202606/plugins_tab.md)

## Description

Reuse the confirm-preview modal and tracked-task pattern for single-plugin update and update-all, powered by plan_update and execute_update. Handle not-installed, no-plugins, and unknown outcomes with CLI-matching messaging, refresh after completion, and add update preview snapshots.

## Notes

[2026-06-26T15:46:07Z · bryanbugyi34@gmail.com] COMMIT: 37f29042f

## Dependencies

- **Depends on:** [sase-59.4](sase-59.4.md) ✓ · ⧖ 2026-06-26
- **Blocks:** [sase-59.6](sase-59.6.md) ✓ · ⧖ 2026-06-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-59.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-59.5/README.md) | [sase-59.5](sase-59.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a57001b`](https://github.com/sase-org/sase/commit/a57001bc24b88392193fd89d9d7218d032ded315) | feat(tui): add Plugins update and update-all actions with confirm-preview (sase-59.5) | [sase-59.5](sase-59.5.md) | 2026-06-26 11:46:20 EDT |
