# Bead: sase-8v.4 — Owner-sharded v2 hood snapshots and beautiful overviews

[Bead Pages](../README.md) / [sase-8v](README.md) / sase-8v.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8v.4` · **Size:** large
**Created:** 2026-07-23 12:59:09 EDT
**Plan:** [202607/global\_agent\_hoods.md](https://github.com/sase-org/sase--plans/blob/main/202607/global_agent_hoods.md)

## Description

Publish complete project-scoped top-level hood snapshots, active/terminal/dismissed family data, deterministic owner indexes, and linkable agent/family Markdown through a conflict-resistant v2 sidecar layout.

## Notes

[2026-07-23T21:54:46Z · bryanbugyi34@gmail.com] COMMIT: 4b7d9a90f

[2026-07-30T22:13:33Z · bryanbugyi34@gmail.com] [2026-07-23T20:20:50Z · bryanbugyi34@gmail.com] (restored 2026-07-30) HEADS-UP (unrelated launch-fix landing in shared scan/provenance code you depend on): src/sase/agent/names/_registry_entries.py local_entry_provenance now derives canonical_global_name best-effort — un-globalizable legacy names (family-member fanout like 'foo--role.f-0') get canonical_global_name=None instead of raising ValueError and aborting the whole registry rebuild. The scan/provenance flow is otherwise unchanged; rebase onto it before extending the v2 snapshot work. See sase-8v.3 notes for details.

## Dependencies

- **Depends on:** [sase-8v.1](sase-8v.1.md) ✓ · ⧖ 2026-07-23
- **Depends on:** [sase-8v.3](sase-8v.3.md) ✓ · ⧖ 2026-07-23
- **Blocks:** [sase-8v.5](sase-8v.5.md) ✓ · ⧖ 2026-07-23
- **Blocks:** [sase-8v.6](sase-8v.6.md) ✓ · ⧖ 2026-07-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8v.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8v.4.md) | [sase-8v.4](sase-8v.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2464be5`](https://github.com/sase-org/sase/commit/2464be5462bd99580d0a91b2802abea3560e9064) | feat(agents): publish owner-sharded v2 hood snapshots (sase-8v.4) | [sase-8v.4](sase-8v.4.md) | 2026-07-23 17:54:50 EDT |
