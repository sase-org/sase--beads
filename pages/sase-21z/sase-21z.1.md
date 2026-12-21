# Bead: sase-21z.1 — Record every row a manual refresh fixes

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.1` · **Size:** medium
**Created:** 2026-12-21 08:52:07 EST · **Closed:** 2026-12-21 10:28:10 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

rr-witness: log one refresh.manual_fixed JSONL event per visible row that a manual "This tab" refresh changes, with root-cause attribution fields, and add rows_changed / max_staleness_ms to the refresh.auto_tick span and its bench.

## Notes

[2026-12-21T14:38:07Z · sase-21z.1--1] PROPOSED FOLLOW-UP: just check lint (symvision) leftover unused-public provider_badge_markup and projected_detail_row_version reproduce on clean master after sase-bob is opened — already tracked by sase-21y

[2026-12-21T14:38:17Z · sase-21z.1--1] PROPOSED FOLLOW-UP: first just check failed on sase-bob URI pragmas for BeadBindingError/bind_turn_bead/launch_proc_status until sase repo open sase-bob; Athena cache still frozen at f683b1e — already tracked by sase-20b

[2026-12-21T14:50:19Z · sase-21z.1--1] PROPOSED FOLLOW-UP: tests/fakey/test_runner_slots_e2e.py::test_installed_research_swarm_quarter_weights_fill_one_fakey_capacity_unit fails identically on clean master (assert 5 == 4: extra %wait:research.0.image unit; installed plugin has no %id(linker)

[2026-12-21T15:28:10Z · sase-21z.1--1] rr-witness logs refresh.manual_fixed per visible This-tab row change and adds rows_changed/max_staleness_ms to refresh.auto_tick. Privatized in-file witness helpers and made poll_agent_status_is_inflight public for the cross-file consumer. 60 witness/dispatch/auto-tick tests passed. No leftover --epic-symbol entries. Remaining just check reds reproduce on clean master: sase-21y unused-public leftovers and fakey research-swarm unit count (extra %wait:research.0.image).

## Dependencies

- **Blocks:** [sase-21z.2](sase-21z.2.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-21z.3](sase-21z.3.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-21z.4](sase-21z.4.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21z.1.md) | [sase-21z.1](sase-21z.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0a1e023`](https://github.com/sase-org/sase/commit/0a1e0236c33ee5c6df73aec48378cef4ec6b6f00) | feat(ace): record Agents-tab rows a manual refresh has to fix | [sase-21z.1](sase-21z.1.md) | 2026-12-21 10:30:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21z.1--1][1] | Need the phase scope, notes, and whether remaining work was recorded after just check failed | 1 |
| read-by | [agent:sase-221.1][2] | Check existing tracking for unused-public ACE TUI symbols surfaced by the required check | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21z.1.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.1/README.md

<!-- sase:referenced-by:end -->
