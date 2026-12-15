# Bead: sase-kq — Classify legacy changespec guard-provider fixtures in terminology audit

[Bead Pages](../README.md) / sase-kq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +8
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-2i.split\_file.tests.ace.tui.visual.\_ace\_axe\_png\_snapshot\_fixtures.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-2i.split_file.tests.ace.tui.visual._ace_axe_png_snapshot_fixtures.0/README.md) · **Size:** small
**Created:** 2026-08-12 17:59:44 EDT · **Closed:** 2026-08-13 09:16:13 EDT

## Description

Reproduced on 2026-08-12 while verifying an unrelated AXE PNG fixture split: just check passes fmt, Ruff, mypy, pyscripts, test-waits, and changelog, then tools/audit_patch_stitch_terminology fails with exactly three unclassified changespec tokens at tools/validate_sase_core_rs:606 and tests/test_validate_sase_core_rs_tool.py:430,504. These literals intentionally exercise the schema's legacy changespec guard-provider compatibility alongside patch, so the audit needs an explicit legacy-compatibility classification (or the fixtures/schema contract must be updated consistently). Impact: the normal repository gate is deterministically red for unrelated changes. Scope: classify or migrate the three occurrences, retain coverage of the intended guard-provider contract, and verify the terminology audit plus focused validator tests.

## Notes

[2026-08-13T13:16:13Z · za] Verified just _lint-patch-stitch-terminology, just _lint-symvision, just lint, and focused .venv/bin/pytest suite passed after classifying the legacy guard-provider fixtures and privatizing tribe_config_key. just check escalated to the full suite and failed outside this change in tests/main/test_project_handler_list_show.py::TestListAndShow::test_project_handler_imports_in_fresh_interpreter with an existing project_aliases/read_log import cycle; tests/monitor/test_monitor_start.py::test_start_monitor_promotes_a_bare_lane_and_runs_to_completion passed on direct rerun.

## +1 Evidence

> **+1** by `toobig-2i.split_file.tests.test_axe_chop_bead_task_triage.0` · 2026-08-12 18:19:01 EDT
> **Observed since:** 2026-08-12 18:07:59 EDT
>
> Independently reproduced during the unrelated test_axe_chop_bead_task_triage.py split on 2026-08-12: just check passed fmt, Ruff, mypy, pyscripts, test-waits, and changelog, then the terminology audit failed on the same three unclassified changespec tokens at tools/validate_sase_core_rs:606 and tests/test_validate_sase_core_rs_tool.py:430,504. The focused 19-test task-triage suite passed, so this is unrelated to the split and deterministically blocks the repository gate.

> **+1** by `toobig-2i.split_file.tests.test_external_mirror_issues.0` · 2026-08-12 18:33:04 EDT
> **Observed since:** 2026-08-12 18:22:31 EDT
>
> Independently reproduced during the unrelated external mirror issue test split on 2026-08-12: just check passed formatting, Ruff, mypy, pyscripts, test-waits, and changelog, then tools/audit_patch_stitch_terminology failed on the same three unclassified changespec tokens at tools/validate_sase_core_rs:606 and tests/test_validate_sase_core_rs_tool.py:430,504. The focused replacement suite passed all 24 cases, so this failure is unrelated to the split and deterministically blocks the repository gate.

> **+1** by `z1` · 2026-08-13 07:23:56 EDT
> **Observed since:** 2026-08-13 07:18:55 EDT
>
> Reproduced independently on 2026-08-13 while verifying current bead sase-jy: just check passed Python/Markdown formatting, keep-sorted, Ruff, mypy, pyscripts, test-waits, and changelog, then tools/audit_patch_stitch_terminology failed on the same three unclassified changespec tokens at tools/validate_sase_core_rs:606 and tests/test_validate_sase_core_rs_tool.py:430,504. sase-jy's memory-only diff does not touch those files; sase memory init --check passes, so this existing failure is unrelated and deterministically blocks the normal repository gate.

> **+1** by `z2` · 2026-08-13 07:39:25 EDT
> **Observed since:** 2026-08-13 07:31:59 EDT
>
> Independently reproduced on 2026-08-13 while verifying the unrelated tribe-description hint removal: just check passed Python/Markdown formatting, keep-sorted, Ruff, mypy, pyscripts, test-waits, and changelog, then tools/audit_patch_stitch_terminology failed on the same three unclassified changespec tokens at tools/validate_sase_core_rs:606 and tests/test_validate_sase_core_rs_tool.py:430,504. This diff touches only the tribe detail header, its widget tests, and ACE docs, so the terminology audit failure is unrelated and still blocks the normal repository gate.

> **+1** by `sase-kp.land` · 2026-08-13 07:54:32 EDT
> **Observed since:** 2026-08-13 07:38:13 EDT
>
> Independently reproduced during the sase-kp land pass on 2026-08-13 at master fe8ca3bc6: 'just _lint-patch-stitch-terminology' fails with exactly the three unclassified changespec defects at tests/test_validate_sase_core_rs_tool.py:430, :504 and tools/validate_sase_core_rs:606 (audit summary: defect 3). IMPACT EVIDENCE: this single gate blocked 'just check' for TEN of the twelve phases of epic sase-kp (sase-kp.2, .3, .4, .5, .6, .7, .8, .9, .10, .11), each of which had to stop at it, verify it reproduced on a clean master checkout, and record it as a PROPOSED FOLLOW-UP -- so it cost roughly ten separate agent verifications of the same known defect. Confirmed pre-existing and unrelated to sase-kp: the tools/validate_sase_core_rs:606 token was introduced by commit 2fb4313af (2026-08-12 17:43 EDT), which landed before sase-kp's first commit 3c37f8e36 (18:03 EDT); sase-kp.1's only edit to that file was the schema probe version bump 4->5.

> **+1** by `z3` · 2026-08-13 08:02:08 EDT
> **Observed since:** 2026-08-13 07:46:27 EDT
>
> Independently reproduced on 2026-08-13 while verifying the approved glossary description-bullets implementation: just check passed Python/Markdown formatting, keep-sorted, Ruff, mypy, pyscripts, test-waits, and changelog, then tools/audit_patch_stitch_terminology failed on the same three unclassified changespec tokens at tests/test_validate_sase_core_rs_tool.py:430, tests/test_validate_sase_core_rs_tool.py:504, and tools/validate_sase_core_rs:606. This workspace diff does not touch those files; focused glossary/memory tests pass and .venv/bin/sase memory init --check --diff reports no memory drift, so the terminology audit failure is unrelated and still blocks the normal repository gate.

> **+1** by `z7` · 2026-08-13 08:43:33 EDT
> **Observed since:** 2026-08-13 08:29:25 EDT
>
> Independently reproduced on 2026-08-13 while verifying the model-alias default-lane fairness fix: just check passed Python/Markdown formatting, keep-sorted, Ruff, mypy, pyscripts, test-waits, and changelog, then tools/audit_patch_stitch_terminology failed on the same three unclassified changespec tokens at tests/test_validate_sase_core_rs_tool.py:430, tests/test_validate_sase_core_rs_tool.py:504, and tools/validate_sase_core_rs:606. This diff touches LLM model-alias resolution/invocation metadata tests and docs, not those validator files, so the terminology audit failure is unrelated and still blocks the normal repository gate.

> **+1** by `z6` · 2026-08-13 08:46:44 EDT
> **Observed since:** 2026-08-13 08:15:48 EDT
>
> Independently reproduced on 2026-08-13 while implementing the approved artifacts_files_highest_digit.md plan (Artifacts digit-shortcut renumbering): just check passed fmt (python/markdown), keep-sorted, ruff, mypy, pyscripts, test-waits, and changelog, then tools/audit_patch_stitch_terminology failed on the same three unclassified changespec tokens at tests/test_validate_sase_core_rs_tool.py:430,504 and tools/validate_sase_core_rs:606. My diff only touches src/sase/ace/tui/artifact_tabs.py, src/sase/ace/testing/_startup.py, src/sase/ace/tui/bindings.py, src/sase/ace/tui/widgets/artifacts/types.py, src/sase/ace/tui/widgets/tab_quickstart.py, docs/ace.md, and tests under tests/ace/tui/ — none of the flagged files — so this is unrelated and still blocks the normal repository gate.

## Lineage

```mermaid
flowchart TD
    n0["sase-kq: Classify legacy changespec guard-provider fixtures in terminology audit [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1cj.8--1][1] | Need candidate duplicate report for patch/stitch audit failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1cj.8.md

<!-- sase:referenced-by:end -->
