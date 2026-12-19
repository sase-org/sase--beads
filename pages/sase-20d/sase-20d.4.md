# Bead: sase-20d.4 — Harvest and reactions support for attached workers

[Bead Pages](../README.md) / [sase-20d](README.md) / sase-20d.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9p.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.9p.plan.md) · **Assignee:** `sase-20d.4` · **Size:** medium
**Created:** 2026-12-18 13:51:17 EST · **Closed:** 2026-12-19 09:33:51 EST
**Plan:** [202612/bob\_task\_bead\_claim.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_bead_claim.md)

## Description

bob-harvest-and-reactions-attached: track worker_agent/worker_run, add direct-to-plan harvest upgrade, and handle skill-claimed research linker handoff.

## Notes

[2026-12-19T14:33:24Z · sase-20d.4] PROPOSED FOLLOW-UP: sase tool run check against PyPI sase 0.18.1 still fails mypy in sase_api.py (AgentNamedLookupUnavailable, include_dead, FeatureFlag.approved_launch, BeadProject.record_return) — already tracked by sase-219

[2026-12-19T14:33:33Z · sase-20d.4] PROPOSED FOLLOW-UP: isolated sase-bob venv without user #research_swarm macros fails 7 research-mode tests identically on the clean tree (draft/harvest/reactions/scan/preview); they pass in the sase workspace venv that loads those macros

[2026-12-19T14:33:51Z · sase-20d.4] Attached harvest/reactions look up worker_agent/worker_run and refuse recycled short names while matching later turns via artifacts_dir or agent_meta.bead_id. Direct Failed/no-return with a child plan upgrades to plan and maps Epic progress then Review. Skill-claimed linker .final+.linker completes a verified explicit report or maps Failed · report not registered; complete errors stay Checking. Redo of a claimed generation with empty dispatch_ok holds and does not launch. 21 new harvest/reactions tests passed; ruff clean. sase tool run check still fails on clean-tree PyPI sase 0.18.1 mypy (sase-219) and 7 research_swarm tests in an isolated venv.

## Dependencies

- **Depends on:** [sase-20d.3](sase-20d.3.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [sase-20d.5](sase-20d.5.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-20d.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.4/README.md) | [sase-20d.4](sase-20d.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@c77a257`](https://github.com/bobs-org/sase-bob/commit/c77a257f490bb3044d22213ad7275722e9c3f08f) | feat(harvest): track attached workers and escalate direct to plan | [sase-20d.4](sase-20d.4.md) | 2026-12-19 09:35:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-20d.4][1] | Need the phase scope, design file, notes, and DECISIONS before continuing | 5 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.4/README.md

<!-- sase:referenced-by:end -->
