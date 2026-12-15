# Bead: sase-7s.1 — Agent CLI update service layer and provider metadata

[Bead Pages](../README.md) / [sase-7s](README.md) / sase-7s.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7s.1`
**Created:** 2026-07-19 19:42:47 EDT
**Plan:** [202607/agent\_cli\_updates.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_cli_updates.md)

## Description

'Agent CLI update service layer and provider metadata' section: enrich the sase_llm install-metadata hook with update/docs fields, add the src/sase/agent_clis/ package (detection, latest-version oracle, plan/execute operations, typed runner), and consolidate doctor setup hints onto the enriched metadata.

## Notes

[2026-07-20T00:54:24Z · bryanbugyi34@gmail.com] COMMIT: 41cad203f

[2026-07-30T22:10:09Z · bryanbugyi34@gmail.com] [2026-07-20T00:51:33Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented enriched provider install/update metadata and doctor hint consolidation; added the shared agent_clis detection, npm/homebrew/self-managed strategy planner, TTL latest-version cache with offline behavior, typed shell-free runner, sequential executor with version reprobes, and comprehensive fake-only unit coverage. Verified with focused tests and the full just check gate.

## Dependencies

- **Blocks:** [sase-7s.2](sase-7s.2.md) ✓ · ⧖ 2026-07-19
- **Blocks:** [sase-7s.3](sase-7s.3.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7s.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7s.1/README.md) | [sase-7s.1](sase-7s.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`fec5fa6`](https://github.com/sase-org/sase/commit/fec5fa69e2d054ab787e21e4dc52940de319ae04) | feat: add agent CLI update service layer (sase-7s.1) | [sase-7s.1](sase-7s.1.md) | 2026-07-19 20:54:27 EDT |
