# Bead: sase-zm.1 — Establish integration prerequisites and acceptance fixtures

[Bead Pages](../README.md) / [sase-zm](README.md) / sase-zm.1

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ↳ phase · **↺ Reopened:** ↺2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0jh](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0jh.md) · **Assignee:** `sase-zm.1` · **Size:** medium
**Created:** 2026-09-11 11:21:38 EDT · **Closed:** 2026-09-17 15:30:44 EDT
**Plan:** [202609/command\_capacity.md](https://github.com/sase-org/sase--plans/blob/main/202609/command_capacity.md)

## Previously Closed

> ↺ Closed 2026-09-11T18:04:54Z · done
>
> (none)
>
> Reopened 2026-09-12T09:40:08Z by a status update

> ↺ Closed 2026-09-11T16:18:20Z · done
>
> (none)
>
> Reopened 2026-09-11T17:33:27Z by a status update

## Description

baseline: record the current weighted-capacity and monitor contracts, add the external bead dependencies described below to the affected materialized phases, and establish representative accounting, verification, and UI fixtures without enabling new behavior.

## Notes

[2026-09-11T16:16:46Z · sase-zm.1] BASELINE RECORD (sase-zm.1). No new admission/tool/meter behavior; fixtures freeze today's contracts.

REVISIONS (this turn): SASE db535fabd; sase-core pin sase-core-revision.txt=0a72d7df (v0.34.4); opened gh:sase-org/sase-core 949840f (v0.34.6); linked sase-core later fast-forwarded by just _setup to fcbecc0 (v0.34.7); opened gh:sase-org/sase-research-artifacts 8f00896; chezmoi 0d334e8d at /home/bryan/.local/share/chezmoi. Research sidecar research:202609/command_capacity_and_load_meter/... is missing; used immutable snapshot file:explicit:ac538c08bf1b84d3a9491b12.

PREREQUISITES: sase-z4 still in_progress (remaining sase-z4.6.5.4.5 published floors; visual-corpus sase-z4.6.5.4.4 closed). sase-zl still in_progress (phases .6-.12 open; .1-.5 closed). Added external deps: sase-zm.2 depends on sase-z4; sase-zm.5 depends on sase-zl. Did not edit contested z4/zl runtime sources.

HISTORICAL vs REPRODUCED: (1) 99x0.1 waiter blocked at limit 10 — historical sase-z4 landing note; live Rust policy NOW admits that waiter (fixture repeated_0_1_admits_fitting_waiter). (2) serial lineage double-count — historical; current policy occupies max 2.0 not 4.0. (3) stale agents-pane goldens expecting '[0/10 running' — historical; sase-z4.6.5.4.4 regenerated strip goldens to N.N/10.0; accepted PNGs exist. Residual non-strip visual failures remain on that phase's follow-up, not re-run here. (4) installed research_swarm %wait(priority=...) — still owned by sase-z4.6.5.4.5; opened plugin SOURCE already emits %q(w=0.25). No fabricated benchmarks.

CURRENT CONTRACTS: runner_capacity schema 2; continuation wire 1; fleet protocol 1; default queue_weight 1.0; packaged max_running_agents 10; chezmoi overlays athena/apollo/kellys_mbp have identity only (no max_running_agents); requested 32/8/4 not written. Lander still %q(w=2.0). monitor start has no --weight. No sase tool command. Serial lineage uses conservative max; parallel members add; pending gates occupy 0; monitor member shares serial claim. Pytest automatic worker ranges 32→4-14, 8→4-4, 4→4-4. Scoped gear never queues; refused gear escalates to full lane (mode=fast). Seven public recipes still enter _setup/_venv before work; _setup can rust-install. Agents header still hides unless fleet/loading; left prefix is _append_capacity_prefix with minimum_decimal True (8.0/10.0) and exact-full styled red.

FIXTURES: tests/fixtures/command_capacity/{contracts,accounting,selection,ui}.json; tests/_command_capacity_baseline.py; tests/test_command_capacity_baseline.py; tests/ace/tui/widgets/test_command_capacity_ui_baseline.py.

[2026-09-11T16:17:25Z · sase-zm.1] PROPOSED FOLLOW-UP: just check blocked at _setup by missing core binding provider_usage_normalize_grok_billing — SASE HEAD db535fabd requires it; linked/opened sase-core through v0.34.7 still lack the export, so _setup fails before lint/tests. Unrelated to command-capacity fixtures.

[2026-09-11T16:18:20Z · sase-zm.1] Added external deps sase-zm.2→sase-z4 and sase-zm.5→sase-zl; froze current weighted-capacity/monitor/selection/UI contracts as tests/fixtures/command_capacity plus 22 passing pytest (ruff+mypy on new files). Live Rust admits 99×0.1+0.1 waiter, serial max not sum, parallel add. No sase tool/capacity activation. just check blocked pre-existing at _setup missing provider_usage_normalize_grok_billing. epic-symbols clean.

[2026-09-11T18:04:11Z · sase-zm.1] BASELINE RECORD (sase-zm.1). No new admission/tool/meter behavior; fixtures freeze today's contracts.

REVISIONS (this turn): SASE 94c5a875d; sase-core pin sase-core-revision.txt=0a72d7df; opened gh:sase-org/sase-core 45caac5 (v0.34.9); linked sase-core fast-forwarded by rust-install to 45caac5 (v0.34.9); opened gh:sase-org/sase-research-artifacts 8f00896; opened gh:bbugyi200/dotfiles (chezmoi linked alias failed; help example `sase repo open chezmoi` also fails) 0d334e8d. Research sidecar research:202609/command_capacity_and_load_meter/... is missing; used immutable snapshot file:explicit:ac538c08bf1b84d3a9491b12.

PREREQUISITES: sase-z4 still in_progress (remaining sase-z4.6.5.4.5 published floors; visual-corpus sase-z4.6.5.4.4 closed). sase-zl still in_progress (open .8 .9 .11 .12; .1-.7 and .10 closed). External deps already present: sase-zm.2 depends on sase-z4; sase-zm.5 depends on sase-zl. Did not edit contested z4/zl runtime sources.

HISTORICAL vs REPRODUCED: (1) 99x0.1 waiter blocked at limit 10 — historical sase-z4 landing note; live Rust NOW admits that waiter (test_repeated_0_1_admits_fitting_waiter). (2) serial lineage double-count — historical; current policy occupies max 2.0 not 4.0. (3) stale agents-pane goldens expecting '[0/10 running' — historical; accepted PNGs and panel tests use N.N/10.0. Residual non-strip visual follow-up stays on sase-z4. (4) installed research_swarm %wait(priority=...) — still owned by sase-z4.6.5.4.5; opened plugin SOURCE already emits %q(w=0.25). No fabricated benchmarks.

CURRENT CONTRACTS: runner_capacity schema 2; continuation wire 1; fleet protocol 1; default queue_weight 1.0; packaged max_running_agents 10; chezmoi overlays athena/apollo/kellys_mbp have identity only (no max_running_agents); requested 32/8/4 not written. Lander still %q(w=2.0). monitor start has no --weight. No sase tool command. Serial lineage uses conservative max; parallel members add; pending gates occupy 0; monitor member shares serial claim. Pytest automatic worker ranges 32→4-14, 8→4-4, 4→4-4. Scoped gear never queues; refused gear escalates to full lane (mode=fast). Seven public recipes still enter _setup/_venv before work; _setup can rust-install. Agents header still hides unless fleet/loading; left prefix is _append_capacity_prefix with minimum_decimal True (8.0/10.0) and exact-full styled red.

FIXTURES: tests/fixtures/command_capacity/{contracts,accounting,selection,ui}.json; tests/_command_capacity_baseline.py; tests/test_command_capacity_baseline.py; tests/ace/tui/widgets/test_command_capacity_ui_baseline.py.

VERIFY: 19 pytest passed; ruff clean on new files. just check blocked pre-existing at _setup missing provider_usage_normalize_grok_billing (SASE 94c5a875d requires it; linked/opened sase-core v0.34.9 still lacks the export). Same follow-up as note #2; not re-filed.

[2026-09-11T18:04:54Z · sase-zm.1] Froze current weighted-capacity/monitor/selection/UI contracts as tests/fixtures/command_capacity plus 19 passing pytest (ruff clean on new files). External deps sase-zm.2→sase-z4 and sase-zm.5→sase-zl already present. Live Rust admits 99×0.1+0.1 waiter, serial max not sum, parallel add. No sase tool/capacity activation. just check blocked pre-existing at _setup missing provider_usage_normalize_grok_billing on core v0.34.9. epic-symbols clean.

## References

- [plan:202609/command\_capacity.md](https://github.com/sase-org/sase--plans/blob/main/202609/command_capacity.md)
- [plan:202609/weighted\_queue\_capacity.md](https://github.com/sase-org/sase--plans/blob/main/202609/weighted_queue_capacity.md)
- [plan:202609/weighted\_capacity\_landing\_repairs.md](https://github.com/sase-org/sase--plans/blob/main/202609/weighted_capacity_landing_repairs.md)
- [plan:202609/monitor\_continuations.md](https://github.com/sase-org/sase--plans/blob/main/202609/monitor_continuations.md)
- file:explicit:ac538c08bf1b84d3a9491b12

## Dependencies

- **Blocks:** [sase-zm.2](sase-zm.2.md) ✓ · ⧖ 2026-09-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-zm.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.1/README.md) | [sase-zm.1](sase-zm.1.md) | 0 |
