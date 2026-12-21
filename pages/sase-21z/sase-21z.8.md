# Bead: sase-21z.8 — Add a content-only change cursor to the agent artifact index (sase-core)

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.8

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.8` · **Size:** medium
**Created:** 2026-12-21 08:52:09 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

core-cursor: in the linked sase-core repo, add change_seq, tombstones, a monotonic head, and an index_epoch to the agent artifact index (bumped only on content changes, in the writer's transaction), plus a read-only changes_since binding.

## Dependencies

- **Blocks:** [sase-21z.9](sase-21z.9.md) ◐ · ⧖ 2026-12-21
