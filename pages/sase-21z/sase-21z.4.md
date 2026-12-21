# Bead: sase-21z.4 — Make watcher death visible and the token probe see WAL commits

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.4` · **Size:** medium
**Created:** 2026-12-21 08:52:08 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

watcher-integrity: base _watcher_active() on thread liveness, keep callback errors from killing the watcher silently, add IN_CLOEXEC, stat the index -wal file, stop poisoning deltas on day-shard creation, and add marker allowlist parity.

## Dependencies

- **Depends on:** [sase-21z.1](sase-21z.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-21z.9](sase-21z.9.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.4/README.md) | [sase-21z.4](sase-21z.4.md) | 0 |
