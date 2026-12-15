# Bead: sase-8k.4 — Hidden agents sidecar foundation

[Bead Pages](../README.md) / [sase-8k](README.md) / sase-8k.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8k.4` · **Size:** medium
**Created:** 2026-07-22 10:53:46 EDT
**Plan:** [sase/repos/plans/202607/agents\_sidecar\_repo.md](https://github.com/sase-org/sase--plans/blob/main/sase/repos/plans/202607/agents_sidecar_repo.md)

## Description

'Hidden agents sidecar foundation' section: introduce the intrinsically hidden `agents` sidecar role, default injection for sase-managed projects, the machine-level clone location under ~/.sase, and project-local disable/visibility controls.

## Notes

[2026-07-22T15:54:50Z · bryanbugyi34@gmail.com] COMMIT: ba0a3cd92

[2026-07-30T22:12:56Z · bryanbugyi34@gmail.com] [2026-07-22T15:49:21Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented hidden agents sidecar foundation: implicit default injection with opt-outs, intrinsic filtering, stable machine-scoped clone paths, inventory/path/open behavior, launch metadata isolation, schema/docs, and regression coverage. Focused suite: 103 passed. Static checks passed; full suite retained unrelated baseline/flaky failures documented in the implementation handoff.

[2026-07-30T22:12:59Z · bryanbugyi34@gmail.com] [2026-07-22T15:54:06Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 120269c8c

## Dependencies

- **Blocks:** [sase-8k.5](sase-8k.5.md) ✓ · ⧖ 2026-07-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8k.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8k.4.md) | [sase-8k.4](sase-8k.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ba0a3cd`](https://github.com/sase-org/sase/commit/ba0a3cd92f02754effe0db0f647ff21c82b8b32f) | feat: add hidden agents sidecar foundation (sase-8k.4) | [sase-8k.4](sase-8k.4.md) | 2026-07-22 11:54:46 EDT |
