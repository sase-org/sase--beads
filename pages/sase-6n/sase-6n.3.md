# Bead: sase-6n.3 — %tribe directive, CLI, and @-prefix display

[Bead Pages](../README.md) / [sase-6n](README.md) / sase-6n.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6n.3`
**Created:** 2026-07-17 17:35:00 EDT
**Plan:** [202607/agent\_clans\_families\_tribes.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_clans_families_tribes.md)

## Description

'Phase tribe' section: replace %g|%group with %t|%tribe, rename the sase agent tag CLI to tribe, and display tribes with an @ prefix across the TUI.

## Notes

[2026-07-17T22:06:03Z · bryanbugyi34@gmail.com] COMMIT: f12c5602f

[2026-07-30T22:02:50Z · bryanbugyi34@gmail.com] [2026-07-17T22:03:44Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented %tribe/%t with legacy %group/%g removal, renamed the public agent CLI to 'sase agent tribe', changed Agents-tab tribe labels to @ prefixes, refreshed affected PNG goldens, and passed just check.

## Dependencies

- **Blocks:** [sase-6n.5](sase-6n.5.md) ✓ · ⧖ 2026-07-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6n.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6n.3/README.md) | [sase-6n.3](sase-6n.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`01661d3`](https://github.com/sase-org/sase/commit/01661d3c9b965e3fb86afd4000b2c43122f2e42f) | feat(agent)!: replace group terminology with tribes (sase-6n.3) | [sase-6n.3](sase-6n.3.md) | 2026-07-17 18:06:06 EDT |
