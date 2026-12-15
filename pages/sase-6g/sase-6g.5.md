# Bead: sase-6g.5 — Aggregate root status and member counts on the Agents tab

[Bead Pages](../README.md) / [sase-6g](README.md) / sase-6g.5

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6g.5`
**Created:** 2026-07-16 18:56:51 EDT
**Plan:** [202607/xprompt\_agent\_families.md](https://github.com/sase-org/sase--plans/blob/main/202607/xprompt_agent_families.md)

## Description

Phase `tui_aggregate` in approved epic plan `sase/repos/plans/202607/xprompt_agent_families.md`.

## Notes

[2026-07-17T00:11:58Z · bryanbugyi34@gmail.com] COMMIT: a0a81e445

[2026-07-30T22:01:11Z · bryanbugyi34@gmail.com] [2026-07-17T00:08:48Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented Agents-tab parallel-family aggregation: retained agent_family_parallel in the TUI model/loaders; aggregate root status now prioritizes input, failure, running, waiting, then all-done; serial plan-chain heuristics remain gated off for parallel members; root rows show live member-state counts from runtime_children; render-cache keys include the counts. Added focused unit, loader parity, cache, fold annotation, and inspected PNG snapshot coverage. Verification: just install; targeted pytest (76 passed); just check (passed).

[2026-07-30T22:01:14Z · bryanbugyi34@gmail.com] [2026-07-17T00:11:21Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 8589a76bb

## Dependencies

- **Depends on:** [sase-6g.3](sase-6g.3.md) ✓ · ⧖ 2026-07-16
- **Blocks:** [sase-6g.6](sase-6g.6.md) ✓ · ⧖ 2026-07-16
- **Blocks:** [sase-6g.7](sase-6g.7.md) ✓ · ⧖ 2026-07-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6g.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6g.5/README.md) | [sase-6g.5](sase-6g.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a0a81e4`](https://github.com/sase-org/sase/commit/a0a81e445a5888e046b68b19603eed054fb01eab) | feat(tui): aggregate parallel agent family status (sase-6g.5) | [sase-6g.5](sase-6g.5.md) | 2026-07-16 20:11:51 EDT |
