# Bead: sase-21z.2 — Bring back the delta-scaled fast path under a large dismissed snapshot

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.2` · **Size:** medium
**Created:** 2026-12-21 08:52:07 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

delta-fastpath: replace the dismissed-bundle bailout in _loading_delta_scaled.py with a cached dismissed-lookup index so 1-16 row exact deltas skip full-corpus prep; target p95 < 150 ms with an 80k-identity snapshot.

## Dependencies

- **Depends on:** [sase-21z.1](sase-21z.1.md) ◐ · ⧖ 2026-12-21
- **Blocks:** [sase-21z.5](sase-21z.5.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.2/README.md) | [sase-21z.2](sase-21z.2.md) | 0 |
