# Bead: sase-21z.9 — Turn index drift into exact deltas through the change cursor

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.9

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.9` · **Size:** medium
**Created:** 2026-12-21 08:52:09 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

cursor-adapter: move the core revision pin, add a thin changes_since facade, and change the Agents token rule from "index drift means skip" to "index drift means a cursor query, then exact deltas"; overflow re-anchors with one Tier-1 load.

## Dependencies

- **Blocks:** [sase-21z.10](sase-21z.10.md) ◐ · ⧖ 2026-12-21
- **Depends on:** [sase-21z.4](sase-21z.4.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [sase-21z.7](sase-21z.7.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [sase-21z.8](sase-21z.8.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.9/README.md) | [sase-21z.9](sase-21z.9.md) | 0 |
