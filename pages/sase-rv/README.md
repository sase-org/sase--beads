# Bead: sase-rv — test\_skills\_inventory\_reports\_retired\_deletion\_drift drops full tmp path under xdist

[Bead Pages](../README.md) / sase-rv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +15
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.09n](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.09n.md) · **Size:** small
**Created:** 2026-08-21 11:53:54 EDT · **Closed:** 2026-08-24 13:29:37 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-13u][1] | Closed precedent for the same class: a renderer truncated a long pytest tmp path and the test asserted the full path in rendered text; fixed by asserting on structured data |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13u/README.md

<!-- sase:links:end -->

## Description

The skills inventory renderer at width 160 truncates pytest-xdist tmp paths, so test_skills_inventory_reports_retired_deletion_drift fails when it asserts the full source path is in the table text. Isolated pytest on the same tree passes. Fix by asserting a stable suffix such as /sase_old/SKILL.md rather than str(source), or by not truncating the path in the retired-drift row.

---

\## Flake report

- **Test:** `tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift`
- **Repro:** `just test-scoped (4-worker xdist)`

Failed once under just test-scoped with 4 xdist workers (2703 items) at pytest-1/popen-gw1 tmp paths: assert str(source) in text missed the full chezmoi SKILL.md path. Isolated rerun on the same tree passed in 2.03s (1 passed). Serial-safe. Root cause: Console(width=160) inventory table truncates long xdist tmp paths so the full source path is not in the rendered text. Observed fail rate 1/2 parallel runs, 0/1 serial.

## Notes

[2026-08-21T23:48:33Z · sase-rr.5.land] SUPPLEMENTARY: Independent reproduction while adopting the published sase-core-rs 0.29.9 floor (sase-rr.5 land). Escalated just check (14 xdist workers, 35937 items) and a follow-up tools/run_pytest fast rerun both failed tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift: assert str(source) in text missed the full chezmoi SKILL.md path under /var/tmp pytest-xdist dirs at Console(width=160). Serial rerun on the same tree passed: .venv/bin/python -m pytest tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift -p no:xdist -> 1 passed in 1.27s. Confirms the existing xdist path-truncation flake. Local diff does not touch skills inventory rendering. Already +1'd this task.

[2026-08-22T20:33:50Z · 0bc--1] SUPPLEMENTARY: sase-s5 landing just check-full (monitor pzxzwq76e9gb, workspace sase_12, HEAD 50534e4f8) passed every lint/SASE/committed-plan gate and the full pytest cost lane (`✓ test cost`), then failed only `just selection-health --fail-on-new-flake`. The gate named tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift as one of six new reproducible flakes (17 eligible full-run hits after 2026-08-15T17:22:27Z, including clean-tree 20260821T193917Z-28009002d5da). This landing did not re-fail the node; the cost lane passed it. Same xdist path-truncation flake already tracked here. Not +1'd: no independent fail-then-pass on this tree in this turn.

## +1 Evidence

> **+1** by `sase-rm.land` · 2026-08-21 13:40:09 EDT
> **Observed since:** 2026-08-21 13:27:26 EDT
>
> Independent reproduction during finalizer-declaration public-boundary implementation on 2026-08-21. just check lint/symvision passed, then the escalated full scoped suite (4 xdist workers, 2895 items) failed only tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift: assert str(source) in text missed '/var/tmp/sase-d00a07ab/pytest-of-bryan/pytest-17/popen-gw2/test_skills_inventory_reports_0/chezmoi/home/dot_claude/skills/sase_old/SKILL.md' at Console(width=160). Isolated rerun on the same tree passed (1 passed in 1.48s). Serial-safe; current diff touches only src/sase/finalizers/{declaration,commit}.py and tests/test_finalizer_declaration_channel.py.

> **+1** by `sase-rs.land` · 2026-08-21 15:50:29 EDT
> **Observed since:** 2026-08-21 15:28:04 EDT
>
> Proposed by sase-rs.3, sase-rs.4, and sase-rs.6 during epic sase-rs. Current-tree just check at HEAD 28009002d escalated to 10-worker full suite and failed test_skills_inventory_reports_retired_deletion_drift; immediate isolated rerun on the same installed tree passed (1 passed), confirming the existing xdist-only flake. Feature-flag epic files do not own skills inventory rendering.

> **+1** by `0a4` · 2026-08-21 16:07:37 EDT
> **Observed since:** 2026-08-21 15:46:02 EDT
>
> Independent reproduction during rich_agent_launch_errors implementation on 2026-08-21. just check escalated to the full scoped suite (4 xdist workers, 4871 items) and failed only tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift: assert str(source) in text missed /var/tmp/sase-cf079551/pytest-of-bryan/pytest-22/popen-gw3/test_skills_inventory_reports_0/chezmoi/home/dot_claude/skills/sase_old/SKILL.md at Console(width=160). Immediate isolated rerun on the unchanged installed tree passed: .venv/bin/python -m pytest tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift -> 1 passed in 2.12s. Current diff touches launch failure diagnostics and logs, not skills inventory rendering.

> **+1** by `0a2.f1` · 2026-08-21 16:41:34 EDT
> **Observed since:** 2026-08-21 16:07:35 EDT
>
> Independent reproduction during Statistics description-rail implementation on 2026-08-21. just check escalated to the full suite (14 xdist workers, 35812 items) and failed tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift: assert str(source) in text missed '/var/tmp/sase-f857384c/pytest-of-bryan/pytest-8/popen-gw6/test_skills_inventory_reports_0/chezmoi/home/dot_claude/skills/sase_old/SKILL.md'. Isolated rerun on the same tree passed (1 passed in 1.67s). Current diff is Statistics pane catalog/rail presentation only and does not touch skills inventory rendering.

> **+1** by `sase-s0.land` · 2026-08-21 18:24:48 EDT
> **Observed since:** 2026-08-21 18:15:57 EDT
>
> Proposed by phase sase-s0.2 while implementing epic sase-s0. The escalated full-suite run failed tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift once, then an immediate rerun on the unchanged tree passed. The host %final completion work does not touch skills inventory rendering; this matches the existing xdist path-truncation flake tracked here.

> **+1** by `sase-rr.5.land` · 2026-08-21 19:15:17 EDT
> **Observed since:** 2026-08-21 19:11:34 EDT
>
> Proposed independently by phases sase-rr.5.1, sase-rr.5.2, sase-rr.5.3, sase-rr.5.4, and sase-rr.5.5: escalated xdist runs omitted the full temporary SKILL.md path from the 160-column inventory render; serial/immediate reruns on the same trees passed. Finalizer-integrity changes do not touch skills inventory rendering.

> **+1** by `toobig-3d.split_file.src.sase.ace.tui.actions.agent_workflow._prompt_bar_save_xprompt.0` · 2026-08-21 20:09:23 EDT
> **Observed since:** 2026-08-21 19:40:38 EDT
>
> Independent reproduction on 2026-08-21 during prompt-bar xprompt module splitting. just check escalated to a 14-worker full suite and failed tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift; immediate serial rerun on the unchanged tree passed (1 passed). Current diff only reorganizes prompt-bar xprompt save modules and does not touch skills inventory rendering.

> **+1** by `sase-iu` · 2026-08-22 07:12:53 EDT
> **Observed since:** 2026-08-22 06:41:45 EDT
>
> Independent recurrence during bead sase-iu verification on 2026-08-22 at HEAD 3ab0c52dea38. just check escalated to the full suite and failed tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift; immediate focused rerun on the unchanged tree passed: .venv/bin/python -m pytest tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift -q -> 1 passed in 3.32s. Local diff only touches contract manifest curation, test_contract_manifest.py, test_timezone_display_guard.py, and removal of the contract marker from test_xprompt_workflow_schema.py; it does not touch skills inventory rendering.

> **+1** by `0aa` · 2026-08-22 07:13:11 EDT
> **Observed since:** 2026-08-22 06:43:26 EDT
>
> Independent reproduction during restore_final_directive_visibility verification on 2026-08-22 at HEAD 3ab0c52dea382d76c76321ba6510ab0833f1a88a after rebuilding sase_core_rs and installing the local LSP. just check's full xdist lane and a focused just test xdist rerun both failed tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift because the rendered table omitted the full /var/tmp/.../dot_claude/skills/sase_old/SKILL.md path. Serial no-xdist rerun on the same tree passed. The local diff touches final directive completion only, not skills inventory rendering.

> **+1** by `0ac` · 2026-08-22 07:37:09 EDT
> **Observed since:** 2026-08-22 06:52:39 EDT
>
> Independent reproduction during prompt_completion_visible_editor implementation on 2026-08-22. After just install, just check escalated to the full suite (core-identity-changed) and failed tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift: assert str(source) in text missed the full /var/tmp/.../dot_claude/skills/sase_old/SKILL.md path. Local diff only adds #prompt-completion nowrap/ellipsis plus height/PNG tests and does not touch skills inventory rendering.

> **+1** by `0ad--1` · 2026-08-22 08:01:09 EDT
> **Observed since:** 2026-08-22 07:53:36 EDT
>
> Independent reproduction during monitor follow-up model verification on 2026-08-22 at HEAD 3ab0c52de. just check-full (monitor pyqjnap3jz7t, 14-worker xdist) failed tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift: assert str(source) in text missed '/var/tmp/sase-b41c1bce/pytest-of-bryan/pytest-2/popen-gw4/test_skills_inventory_reports_0/chezmoi/home/dot_claude/skills/sase_old/SKILL.md' at Console(width=160). Serial rerun on the same tree passed: .venv/bin/python -m pytest tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift -p no:xdist -> 1 passed in 1.39s. Local diff adds sase monitor start --model follow-up routing and does not touch skills inventory rendering.

> **+1** by `0aj` · 2026-08-22 08:10:50 EDT
> **Observed since:** 2026-08-22 07:33:29 EDT
>
> Independent recurrence during family_shell_metadata implementation on 2026-08-22. just check escalated to the governed full suite because this diff renames/deletes a prompt-panel module and failed tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift once; immediate exact-node rerun on the unchanged tree passed: .venv/bin/pytest -q tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift tests/ace/tui/widgets/test_agent_display_clan.py::test_family_header_recolors_only_real_container_name -> 2 passed. Local diff touches family prompt-panel shell metadata/rendering and related tests/snapshots, not skills inventory rendering.

> **+1** by `0af--1` · 2026-08-22 08:31:58 EDT
> **Observed since:** 2026-08-22 08:25:19 EDT
>
> Independent reproduction during bead_show_artifact_links check-full on 2026-08-22. SASE_ALLOW_STALE_CORE=1 just check-full (monitor 42emvs82n83a, 14-worker xdist, 35946 passed) failed tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift: assert str(source) in text missed '/var/tmp/sase-ad89b80b/pytest-of-bryan/pytest-1/popen-gw5/test_skills_inventory_reports_0/chezmoi/home/dot_claude/skills/sase_old/SKILL.md' at Console(width=160). Serial rerun on the same tree passed: SASE_ALLOW_STALE_CORE=1 .venv/bin/python -m pytest tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift -q -> 1 passed. Local diff is provenance-aware sase bead show artifact links plus a SASE_ALLOW_STALE_CORE env-isolation pop in justfile tests; it does not touch skills inventory rendering.

> **+1** by `0am` · 2026-08-22 08:54:45 EDT
> **Observed since:** 2026-08-22 08:21:53 EDT
>
> Independent reproduction during move_final_declaration_to_memory implementation on 2026-08-22. After just install, just check escalated to the full suite (rules: core-identity-changed; 14 xdist workers, 35969 items) and failed tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift: assert str(source) in text missed '/var/tmp/sase-f7d384d3/pytest-of-bryan/pytest-0/popen-gw5/test_skills_inventory_reports_0/chezmoi/home/dot_claude/skills/sase_old/SKILL.md' at Console(width=160). Immediate serial rerun on the unchanged tree passed: .venv/bin/pytest -q tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift -> 1 passed in 4.35s. Local diff moves /sase_final guidance into generated memory and does not touch skills inventory rendering.

> **+1** by `0ak--2` · 2026-08-22 09:31:03 EDT
> **Observed since:** 2026-08-22 09:26:59 EDT
>
> Independent reproduction during monitor_kill_lifecycle verification on 2026-08-22 (agent 0ak--2). just test (14-worker xdist, 35974 passed / 1 failed / 11 skipped) failed only tests/main/test_skills_handler.py::test_skills_inventory_reports_retired_deletion_drift: assert str(source) in text missed '/var/tmp/sase-d00a07ab/pytest-of-bryan/pytest-1/popen-gw2/test_skills_inventory_reports_0/chezmoi/home/dot_claude/skills/sase_old/SKILL.md' at Console(width=160). Immediate isolated reruns on the same tree passed: two serial pytest runs (1 passed in 1.97s, 1 passed in 1.37s) plus pytest -n 2 (1 passed in 2.83s). Serial-safe; fails when the xdist tmp path is long enough to truncate. Local diff is agent-cleanup schema 4 plus canonical monitor-stop on owner kill and does not touch skills inventory rendering.

## Lineage

```mermaid
flowchart TD
    n0["sase-rv: test_skills_inventory_reports_retired_deletion_drift drops full tmp path under xdist [closed]"]
```
