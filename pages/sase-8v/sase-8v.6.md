# Bead: sase-8v.6 — Linked SASE\_AGENT and automatic commit publication

[Bead Pages](../README.md) / [sase-8v](README.md) / sase-8v.6

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8v.6` · **Size:** medium
**Created:** 2026-07-23 12:59:15 EDT
**Plan:** [202607/global\_agent\_hoods.md](https://github.com/sase-org/sase--plans/blob/main/202607/global_agent_hoods.md)

## Description

Stop producing SASE_MACHINE, render the full global SASE_AGENT as an agent/family link, and add an idempotent post-commit targeted publish with a durable retry outbox.

## Notes

[2026-07-24T18:56:47Z · bryanbugyi34@gmail.com] COMMIT: 9564e01e8

[2026-07-30T22:13:47Z · bryanbugyi34@gmail.com] [2026-07-24T18:54:45Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented linked global SASE_AGENT footers with family/solo destinations; removed all new SASE_MACHINE production while preserving legacy cleanup/parsing; added canonical VCS revision resolution; added checkpointed targeted post-commit hood publication with an atomic project-scoped retry outbox drained by later commits/full sync; updated PR rendering, docs, and coverage. Verification: just check passed.

## Dependencies

- **Blocks:** [sase-8v.10](sase-8v.10.md) ✓ · ⧖ 2026-07-23
- **Depends on:** [sase-8v.4](sase-8v.4.md) ✓ · ⧖ 2026-07-23
- **Blocks:** [sase-8v.8](sase-8v.8.md) ✓ · ⧖ 2026-07-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8v.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8v.6/README.md) | [sase-8v.6](sase-8v.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9aab8a7`](https://github.com/sase-org/sase/commit/9aab8a713d27977956c68eb80b4affa9ac41a00b) | feat!: publish linked agent hoods after commits (sase-8v.6) | [sase-8v.6](sase-8v.6.md) | 2026-07-24 14:56:52 EDT |
