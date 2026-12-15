# Bead: sase-9o.5 — Repair existing ghost artifacts, bundles, and registry rows

[Bead Pages](../README.md) / [sase-9o](README.md) / sase-9o.5

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-9o.5` · **Size:** medium
**Created:** 2026-07-25 15:11:34 EDT · **Closed:** 2026-07-26 07:29:24 EDT
**Plan:** [202607/ghost\_imported\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202607/ghost_imported_agents.md)

## Description

'Phase 5 — Repair existing ghost artifacts, bundles, and registry rows' section: add an idempotent, dry-run-by-default repair command that purges already-written future-dated imported state, plus a round-trip regression test proving publish/import/re-publish converges.

## Dependencies

- **Depends on:** [sase-9o.2](sase-9o.2.md) ✓ · ⧖ 2026-07-25
- **Depends on:** [sase-9o.3](sase-9o.3.md) ✓ · ⧖ 2026-07-25
- **Depends on:** [sase-9o.4](sase-9o.4.md) ✓ · ⧖ 2026-07-25

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7ae51f4`](https://github.com/sase-org/sase/commit/7ae51f46342ce4ce6cc86665d748f61f22b84734) | fix(agents): repair future-dated imported state (sase-9o.5) | [sase-9o.5](sase-9o.5.md) | 2026-07-26 07:32:17 EDT |
