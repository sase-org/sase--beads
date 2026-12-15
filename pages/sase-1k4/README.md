# Bead: sase-1k4 — Agent header tests show Project: fake/tmp: project\_display\_label prefers the project\_file-derived key over meta\_project since df61663204

[Bead Pages](../README.md) / sase-1k4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +8
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jy.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md) · **Size:** small
**Created:** 2026-10-11 19:11:50 EDT · **Closed:** 2026-10-26 13:56:04 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ly][1] | Adjacent project-labels-never-keys defect: project_display_label prefers a project_file-derived key; keep the presentation audit green when fixing either |

_Plus 12 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ly/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1jy.4 (note #2) and sase-1jy.6 (note #1) while implementing epic sase-1jy; triaged and filed by the sase-1jy land agent.

Two ACE TUI header tests fail deterministically on master d289b664a6. Both fail in isolation on every run, and both fail on the clean base trees the phase agents stashed back to:

- `tests/test_agent_display_meta_priority.py::TestMetaPatchPriority::test_project_shown_when_no_patch`: it expects `Project: my_project` and gets `Project: fake`.
- `tests/ace/tui/widgets/test_agent_display_workflow_async.py::test_workflow_snapshot_render_reads_state_once_and_uses_parsed_data`: it expects `Project: sase` and gets `Project: tmp`.

Root cause: df61663204 ("feat(projects): show PROJECT_NAME, never directory key, via display snapshot", agent apollo.6t, no bead) changed `project_display_label()` in `src/sase/ace/tui/widgets/prompt_panel/_helpers.py`. It used to return `agent.project_display_name or str(fallback)`; it now returns `agent.project_label or str(fallback)`. `Agent.project_label` (`src/sase/ace/tui/models/agent.py`) falls back to `project_display_name_for(project_file_parent_name(project_file))`. That fallback is never `None` when `project_file` is set, so the header's `fallback` (the step-output `meta_project` / workflow project) can no longer win. Unknown keys resolve to the raw directory key (`fake`, `tmp`), which is the directory-key display the `project-labels-never-keys` decision forbids.

Fix: decide which source should win when `project_display_name` is unset. One option is to prefer the explicit `meta_project` fallback, mapped through the display snapshot, over a `project_file`-derived key. The other is to accept the new contract and update both tests so they set `project_display_name` or `project_file` deliberately. Keep `tests/test_project_display_presentation_audit.py` green either way.

---

\## CI failure

- **Node:** `tests/test_agent_display_meta_priority.py::TestMetaPatchPriority::test_project_shown_when_no_patch`

Fails in isolation on every run on master d289b664a6 and on the clean base trees sase-1jy.4 and sase-1jy.6 stashed back to; the sibling node tests/ace/tui/widgets/test_agent_display_workflow_async.py::test_workflow_snapshot_render_reads_state_once_and_uses_parsed_data fails the same way, and the cause is a code change (df61663204), not timing.

## Notes

[2026-10-26T17:56:04Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Both nodes pass on HEAD (TestMetaPatchPriority::test_project_shown_when_no_patch and test_agent_display_workflow_async.py::test_workflow_snapshot_render_reads_state_once_and_uses_parsed_data). project_display_label in prompt_panel/_helpers.py was reworked by 0a1bdf5279 (2026-10-13).

## +1 Evidence

> **+1** by `sase-1jm.3.1.8.land` · 2026-10-12 02:36:24 EDT
> **Observed since:** 2026-10-12 02:08:06 EDT
>
> Independent reproduction at master 791c1797b9 (sase-1jm.3.1.8 land agent, .venv pytest in isolation): test_agent_display_meta_priority.py::TestMetaPatchPriority::test_project_shown_when_no_patch and test_agent_display_workflow_async.py::test_workflow_snapshot_render_reads_state_once_and_uses_parsed_data both still fail (Project: fake / Project: tmp). Also reported as PROPOSED FOLLOW-UPs by phases sase-1jm.3.1.8.2, .4, and .5, each reproducing on their clean base trees.

> **+1** by `sase-1jx.7.1.land` · 2026-10-12 03:48:42 EDT
> **Observed since:** 2026-10-12 03:31:57 EDT
>
> Independent reproduction at master 4ccfc62c8f while landing sase-1jx.7.1 (proposed by sase-1jx.7.1.2 note #1, sase-1jx.7.1.3 note #1, and sase-1jx.7.1.4 notes #1 and #2). Isolated pytest still fails both nodes: tests/test_agent_display_meta_priority.py::TestMetaPatchPriority::test_project_shown_when_no_patch renders Project: fake, and tests/ace/tui/widgets/test_agent_display_workflow_async.py::test_workflow_snapshot_render_reads_state_once_and_uses_parsed_data renders Project: tmp. Same root cause already recorded on this bead (df61663204). Not caused by project onboarding.

> **+1** by `sase-1jm.4.2.land` · 2026-10-12 11:21:04 EDT
> **Observed since:** 2026-10-12 11:09:22 EDT
>
> Independent repro by sase-1jm.4.2 land agent on master ee673ce10d: tests/ace/tui/widgets/test_agent_display_workflow_async.py::test_workflow_snapshot_render_reads_state_once_and_uses_parsed_data fails in isolation (expects 'Project: sase', renders 'Project: tmp'). Proposed independently by Record epic phases sase-1jm.4.2.1 (note #2), .2 (#2), .3 (#1), .4 (#2); Record code never touches project_display_label.

> **+1** by `sase-1ka.land` · 2026-10-12 11:47:38 EDT
> **Observed since:** 2026-10-12 11:35:08 EDT
>
> sase-1ka land agent (proposed by sase-1ka.3): reproduced on master c9c1df82cc: TestMetaPatchPriority::test_project_shown_when_no_patch and test_workflow_snapshot_render_reads_state_once_and_uses_parsed_data both fail (rendered 'Project: tmp' instead of 'Project: sase'). Unrelated to the plan-gate decision cards epic.

> **+1** by `sase-1jx.12.1.land` · 2026-10-12 14:18:18 EDT
> **Observed since:** 2026-10-12 14:06:32 EDT
>
> Independent reproduction while landing sase-1jx.12.1 (proposed by phase sase-1jx.12.1.3). On master 101c853939 both header tests still fail in isolation: tests/test_agent_display_meta_priority.py::TestMetaPatchPriority::test_project_shown_when_no_patch expects Project: my_project and renders Project: fake; tests/ace/tui/widgets/test_agent_display_workflow_async.py::test_workflow_snapshot_render_reads_state_once_and_uses_parsed_data expects Project: sase and renders Project: tmp. Same project_display_label fallback defect. Not caused by the New Project wizard.

> **+1** by `sase-1jx.land` · 2026-10-12 14:49:38 EDT
> **Observed since:** 2026-10-12 14:21:29 EDT
>
> sase-1jx land agent repro at master 101c853939: test_project_shown_when_no_patch renders 'Project: fake' and test_workflow_snapshot_render_reads_state_once_and_uses_parsed_data renders 'Project: tmp' in isolation. Proposed by sase-1jx.4 #3, sase-1jx.9 #1, sase-1jx.11 #1; not caused by the New Project wizard.

> **+1** by `sase-1jx.13.land` · 2026-10-12 19:30:25 EDT
> **Observed since:** 2026-10-12 19:04:47 EDT
>
> Independent repro from the sase-1jx.13 landing: Master Gate runs 38286839345 through 38319566405 (master 885f5c2f2d..90db7f78eb, Python 3.12) fail tests/ace/tui/widgets/test_agent_display_workflow_async.py::test_workflow_snapshot_render_reads_state_once_and_uses_parsed_data ('Project: tmp' instead of 'Project: sase') and tests/test_agent_display_meta_priority.py::TestMetaPatchPriority::test_project_shown_when_no_patch ('Project: fake' instead of 'Project: my_project'); also reported as KNOWN by sase-1jx.13.3 note #2 and sase-1jx.13.5 note #1. Not caused by the New Project wizard.

> **+1** by `sase-1jx.13.6.land` · 2026-10-12 23:10:37 EDT
> **Observed since:** 2026-10-12 23:00:43 EDT
>
> Relayed independent phase evidence from sase-1jx.13.6.2 #1, .3 #2/#4 and .4 #1: retained ToolRuns 273cb3e17344009dabc48497edf90d4c and 4d3a221ef9dcf0222d255aa0470b4738 fail test_project_shown_when_no_patch (Project: fake vs my_project) and test_workflow_snapshot_render_reads_state_once_and_uses_parsed_data (Project: tmp vs sase), each KNOWN/touched=false with independent witnesses. .4 reproduces the same failures on its clean base. Same df61663204 project_display_label issue; no new lander reproduction claimed, no new task.

## Lineage

```mermaid
flowchart TD
    n0["sase-1k4: Agent header tests show Project: fake/tmp: project_display_label prefers the project_file-derived key over meta_project since df61663204 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:8k--1][1] | Match full-suite failure signatures to existing prompt-hint, session-rendering, and project-label reports | 1 |
| read-by | [agent:sase-1jm.3.1.8.2--1][2] | Cite the existing task that owns the NEW project_display_label test failure | 1 |
| read-by | [agent:sase-1jm.4.2.2][3] | Cite project-label test task for PROPOSED FOLLOW-UP | 1 |
| read-by | [agent:sase-1jm.4.2.3][4] | Check whether this active tracked issue covers the scoped-check failure before recording the phase follow-up | 1 |
| read-by | [agent:sase-1jm.9.8--2][5] | Identify existing ownership for the clean-base Archive grouping and workflow-label failures | 1 |
| read-by | [agent:sase-1jm.9.land][6] | Confirm owner bead state for land triage of sase-1jm.9 check failures | 1 |
| read-by | [agent:sase-1jx.12.1.3--2][7] | Need whether Project fake/tmp header tests are already tracked | 1 |
| read-by | [agent:sase-1jx.12.1.land][8] | Check whether Project fake/tmp header failure is already tracked | 1 |
| read-by | [agent:sase-1jx.7.1.land][9] | Need whether agent-display follow-ups are already tracked | 1 |
| read-by | [agent:sase-1jx.9--1][10] | Check existing tracked follow-up overlap with the clean-base failures from this phase | 2 |
| read-by | [agent:sase-1jy.land][11] | Confirm status and links after filing follow-up | 2 |
| read-by | [agent:sase-1le.20.1.16--1][12] | Need whether existing task beads already track the just-check failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.8k.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jm.3.1.8.2.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.4.2.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.4.2.3/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jm.9.8.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.9.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jx.12.1.3.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jx.12.1.land/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jx.7.1.land/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jx.9.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1le.20.1.16.md

<!-- sase:referenced-by:end -->
