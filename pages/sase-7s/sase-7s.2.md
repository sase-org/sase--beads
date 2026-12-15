# Bead: sase-7s.2 — sase agent-cli command group

[Bead Pages](../README.md) / [sase-7s](README.md) / sase-7s.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7s.2`
**Created:** 2026-07-19 19:42:49 EDT
**Plan:** [202607/agent\_cli\_updates.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_cli_updates.md)

## Description

'sase agent-cli command group' section: add the `sase agent-cli` group with `list` and `update` subcommands (Rich tables, JSON envelopes, dry-run previews, docs-URL-bearing error output) wired through the shared service layer.

## Notes

[2026-07-20T01:18:11Z · bryanbugyi34@gmail.com] COMMIT: afed76574

[2026-07-30T22:10:12Z · bryanbugyi34@gmail.com] [2026-07-20T01:16:28Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented the sase agent-cli group with list/update parsers, dispatch, Rich inventory and update rendering, versioned JSON envelopes, offline/refresh support, exact dry-run previews, docs-bearing failure/skip guidance, required exit codes, bare-group list delegation, and the sase update cross-reference. Added focused parser/handler tests. Verified with read-only real-environment CLI smoke tests and a passing just check.

## Dependencies

- **Depends on:** [sase-7s.1](sase-7s.1.md) ✓ · ⧖ 2026-07-19
- **Blocks:** [sase-7s.4](sase-7s.4.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7s.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7s.2/README.md) | [sase-7s.2](sase-7s.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a3ae3df`](https://github.com/sase-org/sase/commit/a3ae3dfdcdc8c884abf79385c9037198c31301bf) | feat(cli): add agent CLI management commands (sase-7s.2) | [sase-7s.2](sase-7s.2.md) | 2026-07-19 21:18:18 EDT |
