# Bead: sase-6z.4 — Deep tribe sections and statistics

[Bead Pages](../README.md) / [sase-6z](README.md) / sase-6z.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6z.4`
**Created:** 2026-07-18 21:56:21 EDT
**Plan:** [202607/agent\_tribe\_panel.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_tribe_panel.md)

## Description

'Deep tribe sections and statistics' section: off-thread disk-backed tribe sections (replies, slow tool calls) and the level-4 runtime statistics lane with caching and loading states.

## Notes

[2026-07-19T04:13:36Z · bryanbugyi34@gmail.com] COMMIT: fe442baac

[2026-07-30T22:05:57Z · bryanbugyi34@gmail.com] [2026-07-19T04:11:38Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented off-thread tribe REPLIES/SLOW TOOL CALLS enrichment with mixed-unit aggregation, clan/member cache reuse, coalesced last-request-wins workers, identity-checked debounced repaints, and fold-aware loading/count states. Added per-tribe 60s TTL-cached all-time runtime statistics with no-run/missing-index dash state. Added unit, worker, renderer, query, cache, and visual coverage. Verified with just check.

## Dependencies

- **Depends on:** [sase-6z.2](sase-6z.2.md) ✓ · ⧖ 2026-07-18
- **Blocks:** [sase-6z.6](sase-6z.6.md) ✓ · ⧖ 2026-07-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6z.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6z.4/README.md) | [sase-6z.4](sase-6z.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3ae2008`](https://github.com/sase-org/sase/commit/3ae2008ee12a6b1875f71590a98eabcd464261c2) | feat(tui): add deep tribe detail enrichment (sase-6z.4) | [sase-6z.4](sase-6z.4.md) | 2026-07-19 00:13:48 EDT |
