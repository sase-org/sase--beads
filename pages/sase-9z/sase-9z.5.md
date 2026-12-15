# Bead: sase-9z.5 — Validate and repair stored plan links

[Bead Pages](../README.md) / [sase-9z](README.md) / sase-9z.5

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-9z.5` · **Size:** large
**Created:** 2026-07-27 08:39:40 EDT · **Closed:** 2026-07-27 11:12:51 EDT
**Plan:** [202607/durable\_plan\_refs.md](https://github.com/sase-org/sase--plans/blob/main/202607/durable_plan_refs.md)

## Description

doctor: make the health check actually check plan links, add an opt-in repair that rewrites legacy paths to canonical references using the plan `bead_id` reverse index, and migrate the live store.

## Dependencies

- **Depends on:** [sase-9z.1](sase-9z.1.md) ✓ · ⧖ 2026-07-27
- **Depends on:** [sase-9z.2](sase-9z.2.md) ✓ · ⧖ 2026-07-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-9z.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-9z.5.md) | [sase-9z.5](sase-9z.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@b5c37cc`](https://github.com/sase-org/sase-core/commit/b5c37cc7404bcbc9a95868dad61e576a1151bc70) | feat(beads): validate doctor plan references (sase-9z.5) | [sase-9z.5](sase-9z.5.md) | 2026-07-27 11:16:21 EDT |
| sase | [`7ac5b91`](https://github.com/sase-org/sase/commit/7ac5b917c08ebe10f847caacdcabf2a2fcc401a6) | feat(beads): repair legacy design references (sase-9z.5) | [sase-9z.5](sase-9z.5.md) | 2026-07-27 11:18:08 EDT |
