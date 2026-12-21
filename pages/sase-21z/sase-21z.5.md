# Bead: sase-21z.5 — Apply queued exact deltas within seconds, including while composing a prompt

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.5` · **Size:** medium
**Created:** 2026-12-21 08:52:08 EST · **Closed:** 2026-12-21 12:15:00 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

delta-latency: apply queued exact deltas from the 1 s countdown, drain when loading releases, catch up when the prompt closes, and allow bounded deltas while composing; add a mounted Textual freshness test with real timers.

## Notes

[2026-12-21T17:14:48Z · sase-21z.5] PROPOSED FOLLOW-UP: symvision gate fails on unmodified files src/sase/agent/bead_binding.py and src/sase/bead/approved_launch.py (sase-bob external-repo pragma symbols BeadBindingError, BeadBindingConflictError, BindTurnBeadResult, bind_turn_bead, launch_proc_status); sase tool run check stops at lint, blocking the scoped test lane for unrelated phases

[2026-12-21T17:15:00Z · sase-21z.5] delta-latency done: 1s countdown pumps queued exact deltas (bounded to fast-path cap of 16 while composing, NavigationGate-honored, never broad); auto-refresh prompt path pumps bounded deltas instead of pure return; prompt close fires catch-up _on_auto_refresh on true close; drain-on-release already owned by _drain_pending_agents_refresh_work (phase .3) and covered by tests. Verified: 10 new tests in tests/ace/tui/test_agents_delta_latency.py pass (9 unit + 1 mounted Textual freshness test with shortened real timers asserting paint within 3s SLO and rr no-op), 103 pass across 7 neighboring suites, ruff+mypy clean on touched files. sase tool run check red only on pre-existing symvision sase-bob pragma errors in untouched files (recorded as PROPOSED FOLLOW-UP). No --epic-symbol entries remain.

## Dependencies

- **Depends on:** [sase-21z.2](sase-21z.2.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [sase-21z.3](sase-21z.3.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-21z.6](sase-21z.6.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.5/README.md) | [sase-21z.5](sase-21z.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`bd0adf0`](https://github.com/sase-org/sase/commit/bd0adf0b14b949ad487444ae6d9160676bd6fd5e) | feat(ace): apply queued agent deltas from 1s countdown with bounded fast-path | [sase-21z.5](sase-21z.5.md) | 2026-12-21 12:17:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21z.5][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.5/README.md

<!-- sase:referenced-by:end -->
