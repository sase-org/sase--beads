# Bead: sase-21z.7 — Turn capacity drift and project pulses into exact deltas

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.7` · **Size:** medium
**Created:** 2026-12-21 08:52:08 EST · **Closed:** 2026-12-21 13:38:16 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

self-heal: feed capacity_drift's missing and stale dirs into rate-limited exact deltas, bridge project refresh pulses to bounded exact deltas, and dedup notification-burst delta dirs against in-flight work.

## Notes

[2026-12-21T18:38:03Z · sase-21z.7] PROPOSED FOLLOW-UP: sase tool run check fails on two gates outside this phase — symvision rejects the stale --epic-symbol sase-221.3(coordinator_code_stale) Justfile entry (triaged KNOWN, possible owner sase-1xk) and the docs contract rejects reference/automation/scheduler-jobs.md for exceeding its 6000-word budget; neither file is in this phase diff and all gates covering the phase files pass

[2026-12-21T18:38:16Z · sase-21z.7] self-heal done: capacity drift enqueues rate-limited (16 dirs/60s) exact deltas via the shared queue; pulse-only token drift bridges to a bounded (32) project-candidate delta instead of skip; notification dirs dedup against dirty/scheduled/pending work with all-covered short-circuit. Verified: 9 new tests in tests/ace/tui/test_agents_self_heal.py pass; 149+54 neighboring refresh/notification/capacity tests pass; ruff, mypy, fmt, toobig clean. Full check blocked only by two out-of-diff gates (symvision sase-221.3 entry, scheduler-jobs.md budget) recorded as PROPOSED FOLLOW-UP.

## Dependencies

- **Depends on:** [sase-21z.6](sase-21z.6.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-21z.9](sase-21z.9.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.7/README.md) | [sase-21z.7](sase-21z.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a16fe2a`](https://github.com/sase-org/sase/commit/a16fe2aeab15ccd0f8a0bc1e5954bc59ec445cd0) | feat(ace): feed self-heal sources into agent artifact delta queue | [sase-21z.7](sase-21z.7.md) | 2026-12-21 13:40:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21z.7][1] | Need phase notes | 3 |
| read-by | [agent:sase-21z.9][2] | Check the phase's prior Symvision follow-up and whether it matches this check failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.7/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.9/README.md

<!-- sase:referenced-by:end -->
