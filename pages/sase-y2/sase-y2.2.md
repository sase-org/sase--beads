# Bead: sase-y2.2 — Authorize before mutating, with honest machine origin

[Bead Pages](../README.md) / [sase-y2](README.md) / sase-y2.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.04n](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.04n.md) · **Assignee:** `sase-y1.2` · **Size:** medium
**Created:** 2026-09-07 14:58:58 EDT
**Plan:** [202609/machine\_link\_mutations\_off\_primary.md](https://github.com/sase-org/sase--plans/blob/main/202609/machine_link_mutations_off_primary.md)

## Description

authorize-before-mutate: gate every background link-maintenance writer (rename repair, backfill sweep, outbox drain, referenced-by refresh) on machine writability of each sidecar root before any worktree write, skip unauthorized roots with diagnostics, and replace defaulted user mutation origins with explicit machine origin on background commit paths.

## Dependencies

- **Depends on:** [sase-y2.1](sase-y2.1.md) ◐ · ⧖ 2026-09-07
- **Blocks:** [sase-y2.3](sase-y2.3.md) ◐ · ⧖ 2026-09-07
