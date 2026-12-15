# Bead: sase-bd.7 — Core floor bump, docs, and full check

[Bead Pages](../README.md) / [sase-bd](README.md) / sase-bd.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bd.7` · **Size:** small
**Created:** 2026-07-30 13:45:14 EDT · **Closed:** 2026-07-30 15:32:52 EDT
**Plan:** [202607/bead\_close\_integrity.md](https://github.com/sase-org/sase--plans/blob/main/202607/bead_close_integrity.md)

## Description

floor-docs: raise the published sase-core-rs window to the release containing the reducer and event changes, document the close idempotency contract and the projection repair, refresh the beads skill source, and run the full check.

## Notes

[2026-07-30T19:32:52Z · sase-bd.7] Updated core floor/docs/beads skill source and tests; verified with just install and just check.

[2026-07-30T19:34:13Z · sase-bd.7] Verified with just install and full just check passing.

## Dependencies

- **Depends on:** [sase-bd.3](sase-bd.3.md) ✓ · ⧖ 2026-07-30
- **Depends on:** [sase-bd.4](sase-bd.4.md) ✓ · ⧖ 2026-07-30
- **Depends on:** [sase-bd.5](sase-bd.5.md) ✓ · ⧖ 2026-07-30
- **Depends on:** [sase-bd.6](sase-bd.6.md) ✓ · ⧖ 2026-07-30
- **Blocks:** [sase-bd.8](sase-bd.8.md) ✓ · ⧖ 2026-07-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bd.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bd.7/README.md) | [sase-bd.7](sase-bd.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`5a8dc1c`](https://github.com/sase-org/sase/commit/5a8dc1cbadfcdd15df3c45568b6e5bfb5e217374) | build(deps): require sase-core-rs 0.14.2 | [sase-bd.7](sase-bd.7.md) | 2026-07-30 15:35:03 EDT |
