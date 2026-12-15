# Bead: sase-y2.1 — Make removed link indexes committable

[Bead Pages](../README.md) / [sase-y2](README.md) / sase-y2.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.04n](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.04n.md) · **Assignee:** `sase-y1.1` · **Size:** small
**Created:** 2026-09-07 14:58:57 EDT
**Plan:** [202609/machine\_link\_mutations\_off\_primary.md](https://github.com/sase-org/sase--plans/blob/main/202609/machine_link_mutations_off_primary.md)

## Description

stage-removed-link-indexes: validate deleted per-artifact link-index paths by canonical location instead of on-disk content in _group_valid_indexes so rename repairs commit their deletions alongside their rewrites, with regression tests proving one clean commit and no leftover worktree dirt.

## Dependencies

- **Blocks:** [sase-y2.2](sase-y2.2.md) ◐ · ⧖ 2026-09-07
- **Blocks:** [sase-y2.3](sase-y2.3.md) ◐ · ⧖ 2026-09-07
