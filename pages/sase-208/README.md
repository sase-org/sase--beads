# Bead: sase-208 — Legend Plan Tier (tier: legend)

[Bead Pages](../README.md) / sase-208

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.78.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.78.plan.md) · **Assignee:** `sase-208.land`
**Created:** 2026-12-18 10:25:14 EST
**Plan:** [202612/legend\_plan\_tier.md](https://github.com/sase-org/sase--plans/blob/main/202612/legend_plan_tier.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/legend_plan_tier.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/legend_plan_tier.md

<!-- sase:links:end -->

## Description

Ship a research-backed, human-gated tier: legend for multi-epic programs (2+ xlarge phases) layered cleanly over BeadTier.EPIC and EpicApproval across sase-core, sase host, TUI, CLI, stats, and /sase_plan.

## Notes

[2026-12-18T18:26:50Z · sase-205.land] DISCOVERED ISSUE: sase-205.2 proposal #1. Reproduced tests/test_plan_validate.py::test_failure_json_envelope_has_core_parity in isolation on master a99006db9e with workspace core build 941b4303. Line 733 still expects 'tale | epic', while the new sase-208.1 schema supplies 'tale | epic | legend'. Include the assertion in the Python pin/adoption work. This is distinct from closed sase-1k5's decisions.corrects change.

[2026-12-18T23:40:02Z · sase-209.land--1] DISCOVERED ISSUE: sase-208.5 (commit 05b857bc8c) added required keyword-only 'tier' parameter to _stamp_bead_work_decisions() and _reuse_stamped_bead_work_answers() in src/sase/bead/cli_work_from_plan.py without updating 9 tests across tests/test_gate_finish_gaps_exec.py (1), tests/test_gate_finish_gaps_routes.py (5), and tests/test_gate_finish_phase.py (3). All 9 fail with TypeError: missing 1 required keyword-only argument: 'tier' (reproduced in ToolRun ab89e8a968a25e8eb4f148ee6bb38462 and solo pytest on 05b857bc8c).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-208.1](sase-208.1.md) | Add PlanTier::Legend validation and plan discovery in sase-core | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-208.2](sase-208.2.md) | Add legend autonomy, @xlarge floor, phase Done-close guard, status buckets, and stats in sase-core | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-208.3](sase-208.3.md) | Ratchet sase-core pin and add Python legend tier, presentation, config, and display primitives | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-208.4](sase-208.4.md) | Wire host research guards, nesting ban, @xlarge escalation, and EpicApproval legend gate transport | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-208.5](sase-208.5.md) | Preserve legend tier through bead launch, derives-from research links, bead read, and clan summary | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-208.6](sase-208.6.md) | Implement Legend Review modal, R research preview, inbox badges, and Plans/Beads/Agents TUI surfaces | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-208.7](sase-208.7.md) | Add legend CLI support, stats rendering, /sase\_plan skill guidance, and opt-in memory updates | ✓ closed | small | 2026-12-18 | 1 | 1 |
| [sase-208.8](sase-208.8.md) | Add sase-1yx-shaped end-to-end legend tests and verify TUI visual snapshots | ✓ closed | small | 2026-12-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-208: Legend Plan Tier (tier: legend) [in_progress]"]
    n1["sase-208.1: Add PlanTier::Legend validation and plan discovery in sase-core [closed]"]
    n2["sase-208.2: Add legend autonomy, @xlarge floor, phase Done-close guard, status buckets, and stats in sase-core [closed]"]
    n3["sase-208.3: Ratchet sase-core pin and add Python legend tier, presentation, config, and display primitives [closed]"]
    n4["sase-208.4: Wire host research guards, nesting ban, @xlarge escalation, and EpicApproval legend gate transport [closed]"]
    n5["sase-208.5: Preserve legend tier through bead launch, derives-from research links, bead read, and clan summary [closed]"]
    n6["sase-208.6: Implement Legend Review modal, R research preview, inbox badges, and Plans/Beads/Agents TUI surfaces [closed]"]
    n7["sase-208.7: Add legend CLI support, stats rendering, /sase_plan skill guidance, and opt-in memory updates [closed]"]
    n8["sase-208.8: Add sase-1yx-shaped end-to-end legend tests and verify TUI visual snapshots [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n5
    n3 -.-> n6
    n3 -.-> n7
    n4 -.-> n8
    n5 -.-> n8
    n6 -.-> n8
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-208.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.1/README.md) | [sase-208.1](sase-208.1.md) | 1 |
| [bbugyi200.athena.sase-208.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.2/README.md) | [sase-208.2](sase-208.2.md) | 1 |
| [bbugyi200.athena.sase-208.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.3/README.md) | [sase-208.3](sase-208.3.md) | 1 |
| [bbugyi200.athena.sase-208.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.4/README.md) | [sase-208.4](sase-208.4.md) | 1 |
| [bbugyi200.athena.sase-208.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.5/README.md) | [sase-208.5](sase-208.5.md) | 1 |
| [bbugyi200.athena.sase-208.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.6/README.md) | [sase-208.6](sase-208.6.md) | 1 |
| [bbugyi200.athena.sase-208.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-208.7.md) | [sase-208.7](sase-208.7.md) | 1 |
| [bbugyi200.athena.sase-208.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.8/README.md) | [sase-208.8](sase-208.8.md) | 1 |
| [bbugyi200.athena.sase-208.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.land/README.md) | [sase-208](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d9d2a2f`](https://github.com/sase-org/sase-core/commit/d9d2a2f10f2182a470327bc91dba71a2db55f201) | feat(plan): add PlanTier::Legend validation and plan discovery | [sase-208.1](sase-208.1.md) | 2026-12-18 11:14:36 EST |
| sase-core | [`sase-core@c16a27b`](https://github.com/sase-org/sase-core/commit/c16a27baa9e0896b9c38454c8a704d2e67738d64) | feat(core): add legend plan runtime policy and stats | [sase-208.2](sase-208.2.md) | 2026-12-18 11:26:56 EST |
| sase | [`938e144`](https://github.com/sase-org/sase/commit/938e144088d016a5013f0926947fc90cea538c60) | feat(plan): add Python legend tier foundation | [sase-208.3](sase-208.3.md) | 2026-12-18 16:45:24 EST |
| sase | [`05b857b`](https://github.com/sase-org/sase/commit/05b857bc8c1b2ff6a1891118fa1ee7ddc05a2f4d) | feat(bead): preserve legend tier through launch and summaries | [sase-208.5](sase-208.5.md) | 2026-12-18 17:51:38 EST |
| sase | [`9e752ed`](https://github.com/sase-org/sase/commit/9e752ed1b6bde49a07462fbaf1dd97b66ce62862) | feat(tui): add legend plan review modal and pane surfaces | [sase-208.6](sase-208.6.md) | 2026-12-18 17:54:38 EST |
| sase | [`18e8ebf`](https://github.com/sase-org/sase/commit/18e8ebf25cb42a4ac0e315c4da559dfc714a3f6e) | feat(plan,stats): add legend CLI, stats, skill, and memory support | [sase-208.7](sase-208.7.md) | 2026-12-18 18:08:37 EST |
| sase | [`3393e5f`](https://github.com/sase-org/sase/commit/3393e5f06ff6d5215924b9d2dcd9e59f31013b62) | feat(legend): implement legend proposal gates, research checks, and gate transport | [sase-208.4](sase-208.4.md) | 2026-12-18 18:43:13 EST |
| sase | [`71fd9ad`](https://github.com/sase-org/sase/commit/71fd9ad7ace146a53beff39a23e9e83694a13bfb) | feat(legend): add sase-1yx e2e tests and strict review edits | [sase-208.8](sase-208.8.md) | 2026-12-18 19:31:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-204.3--1][1] | Need to confirm KNOWN test failure is tracked by sase-208 | 1 |
| read-by | [agent:sase-208.1][2] | Confirm epic phases and ensure no epic-level notes affect sase-208.1 | 2 |
| read-by | [agent:sase-208.6][3] | Need parent epic context | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.6/README.md

<!-- sase:referenced-by:end -->
