# Bead: sase-92.5 — Evidence-gated v1 payload retirement and dead-code removal

[Bead Pages](../README.md) / [sase-92](README.md) / sase-92.5

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-92.5` · **Size:** medium
**Created:** 2026-07-25 07:05:46 EDT
**Plan:** [202607/agents\_badge\_v1\_residue.md](https://github.com/sase-org/sase--plans/blob/main/202607/agents_badge_v1_residue.md)

## Description

"'Phase 5: Evidence-gated v1 payload retirement and dead-code removal' section: add an explicit dry-run-by-default command that retires this machine's v1 sidecar payload only when the current owner's v2 manifest fully covers it, delete the dead v1 export code, and stop reporting unexported counts derived from the retired manifest."

## Notes

[2026-07-25T14:07:58Z · bryanbugyi34@gmail.com] COMMIT: 06b844116

[2026-07-30T22:15:44Z · bryanbugyi34@gmail.com] [2026-07-25T14:06:18Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented dry-run-by-default 'sase agent retire-v1' with explicit --apply, complete current-owner v2 coverage gating, mixed-machine preservation, exact removed-item reporting, and reuse of the existing locked pull/rebase/commit/push transaction. Removed the dead v1 writer/export helper chain and the legacy-manifest-derived UNEXPORTED status field/column (status schema v4). Added refusal, dry-run immutability, owner-only removal, mixed-machine commit/push, zero-pending post-retirement detection, CLI, status, and audit coverage. Verification: 74 focused impacted tests passed before the final zero-pending case, then all 7 retirement tests passed; full just check passed formatting, Ruff, mypy, Symvision, project/plan validation and ran 21,816 passing tests except two deterministic audit expectations, both updated and separately passing. A later full-check retry was blocked before tests by unrelated global generated sase_beads provider-file drift outside this worktree.

## Dependencies

- **Depends on:** [sase-92.2](sase-92.2.md) ✓ · ⧖ 2026-07-25
- **Depends on:** [sase-92.4](sase-92.4.md) ✓ · ⧖ 2026-07-25
- **Blocks:** [sase-92.6](sase-92.6.md) ✓ · ⧖ 2026-07-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-92.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-92.5/README.md) | [sase-92.5](sase-92.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`712a6b1`](https://github.com/sase-org/sase/commit/712a6b1f3bb1c209e07919f4794acd4f4a0fc211) | feat(agents)!: retire legacy v1 sync payloads (sase-92.5) | [sase-92.5](sase-92.5.md) | 2026-07-25 10:08:03 EDT |
