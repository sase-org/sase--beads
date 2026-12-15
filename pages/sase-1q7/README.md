# Bead: sase-1q7 — test\_repair\_states\_dispatches\_and\_reports\_json raises NameError: handle\_agents\_sync not imported after the agent sync CLI test split

[Bead Pages](../README.md) / sase-1q7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1q5.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q5.land.md) · **Size:** small
**Created:** 2026-10-31 00:32:15 EDT · **Closed:** 2026-10-31 05:15:32 EDT

## Description

\## CI failure

- **Node:** `tests/agents_sync/test_cli_names.py::test_repair_states_dispatches_and_reports_json`

Deterministic, not intermittent: `test_repair_states_dispatches_and_reports_json` calls `handle_agents_sync(args)` at tests/agents_sync/test_cli_names.py:125, but the module imports only `handle_agents_names`. `handle_agents_sync` is defined in src/sase/agents/cli_sync.py and imported only by the sibling tests/agents_sync/test_cli_sync.py. So the node raises `NameError: name 'handle_agents_sync' is not defined` on every run. Reproduced on master cb230adb5e with `.venv/bin/python -m pytest -q tests/agents_sync/test_cli_names.py` (1 failed, 5 passed). Root cause: the c489e94f1e "split agent sync CLI tests" refactor put this repair-states test in the names module without its import. Fix: move the test to tests/agents_sync/test_cli_sync.py (it exercises `sase agent sync --repair-states`), or add `from sase.agents.cli_sync import handle_agents_sync`. Proposed by phase sase-1q5.8 (note #9, KNOWN witness 5bb3b1e84235a7b3172d59e6f5669cbb from just check tool 411fa721b0b9b807077f93a8bb1ac7d4); epic sase-1q5 did not cause it.

## Notes

[2026-10-31T09:15:32Z · sase-1q2.land] Resolved by sase-1q2.6 commit eec20f6ad5: tests/agents_sync/test_cli_names.py imports handle_agents_sync (line 9). The NameError failed test (3) in Master Gate 41182683159, 41181712170 and 41181251890. Master Gate 41185361724 at eec20f6ad5 passes test (3). Closed by the sase-1q2 lander.

## +1 Evidence

> **+1** by `toobig-8x.agent_loader_artifacts.0` · 2026-10-31 03:11:49 EDT
> **Observed since:** 2026-10-31 01:53:04 EDT
>
> Independent reproduction in sase tool run check 8d8f3532b1b6f22323abb1bbd6d9da11 on 2026-10-31: tests/agents_sync/test_cli_names.py::test_repair_states_dispatches_and_reports_json failed at line 125 with NameError: name 'handle_agents_sync' is not defined, matching this task's root cause.

## Lineage

```mermaid
flowchart TD
    n0["sase-1q7: test_repair_states_dispatches_and_reports_json raises NameError: handle_agents_sync not imported after the agent sync CLI test split [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1q2.6--1][1] | Check whether the Full CI agent-sync test failure is already fixed or owned | 1 |
| read-by | [agent:sase-1q4.11--1][2] | Confirm the existing task tracks the clean-base agents-sync CLI test NameError | 1 |
| read-by | [agent:toobig-8x.agent_loader_artifacts.0][3] | Need to confirm an existing task covers the agents-sync NameError reported by check | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q2.6.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q4.11.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8x.agent_loader_artifacts.0/README.md

<!-- sase:referenced-by:end -->
