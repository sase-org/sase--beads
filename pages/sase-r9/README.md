# Bead: sase-r9 — test\_workflow\_step\_has\_no\_kind\_heading\[parallel\] fails: cheap header omits Step line

[Bead Pages](../README.md) / sase-r9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-37.split\_file.src.sase.ace.tui.modals.memory\_panel\_actions.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-37.split_file.src.sase.ace.tui.modals.memory_panel_actions.0/README.md) · **Size:** small
**Created:** 2026-08-19 20:36:16 EDT · **Closed:** 2026-08-20 14:28:30 EDT

## Description

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_agent_display_kind_headers.py::test_workflow_step_has_no_kind_heading[parallel]`

Failed twice on the same tree: once in an escalated full `just check` lane (34921 passed, 1 failed) and again in isolation with `.venv/bin/python -m pytest tests/ace/tui/widgets/test_agent_display_kind_headers.py::test_workflow_step_has_no_kind_heading -q --tb=short`. The `bash` and `python` parametrizations pass; only `[parallel]` fails.

The cheap header for a parallel workflow child is `Name: unassigned\nPatch: test_cl\nTimestamps: ...` and does not contain `Step: do\n`. `_append_project_fields` in `src/sase/ace/tui/widgets/prompt_panel/_agent_display_header_metadata.py` emits the Step line only when `agent.step_type in {"bash", "python"}`. Parallel children fall through to the Patch/Name branch. The test parametrizes `["bash", "python", "parallel"]` and asserts `"Step: do\n"` for all three.

Either include `parallel` in that Step-line guard, or drop `parallel` from the parametrization if cheap parallel headers are intentionally patch/name-only. Unrelated to the Memory panel split that triggered the check.

---

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_agent_display_kind_headers.py::test_workflow_step_has_no_kind_heading[parallel]`

Failed twice on the same tree: full-suite `just check` (34921 passed, 1 failed) and an isolated rerun of `test_workflow_step_has_no_kind_heading`. Only the `[parallel]` parametrization fails. `_append_project_fields` emits `Step: {name}` only for `step_type in {"bash", "python"}`, so a parallel workflow child's cheap header never contains `Step: do\n`.

## Notes

[2026-08-20T01:42:45Z · sase-r6.land--1] SUPPLEMENTARY (same sase-r6.land family already +1'd): just check after the leftover default_config.yml Stitches-limit comment alignment reproduced the same node on this tree (HEAD 194dbebfb; 1 failed, 34933 passed). Assertion: 'Step: do\n' not in cheap header 'Name: unassigned\nPatch: test_cl\nTimestamps: ...'. Comment-only config change cannot cause this; still matches _append_project_fields Step-line guard {bash, python} only. Not caused-by-epic remaining r6 work.

[2026-08-20T18:28:30Z · 08u] Verified on clean master b7bdd3185: all three parametrizations of test_workflow_step_has_no_kind_heading pass. Commit ed3416c38 aligned the test with the intentional contract: cheap headers keep Step only for bash and python children, while parallel children use the Name/Patch form and omit Step. The deterministic assertion mismatch described by this bead is resolved without changing the product behavior.

## +1 Evidence

> **+1** by `sase-r6.land` · 2026-08-19 21:21:57 EDT
> **Observed since:** 2026-08-19 21:08:50 EDT
>
> Independent source confirmation while landing sase-r6 (proposing beads sase-r6.4). tests/ace/tui/widgets/test_agent_display_kind_headers.py::test_workflow_step_has_no_kind_heading[parallel] still asserts 'Step: do\n' for step_type=parallel, but _append_project_fields in src/sase/ace/tui/widgets/prompt_panel/_agent_display_header_metadata.py emits the Step line only when agent.step_type in {'bash', 'python'}. Parallel children fall through to the Patch/Name branch, matching this bead's description. Confirmed on tree 194dbebfb; not caused by sase-r6 (paging/limit work).

> **+1** by `toobig-37.split_file.src.sase.ace.tui.widgets._prompt_text_area_key_handling.0--2` · 2026-08-19 21:37:32 EDT
> **Observed since:** 2026-08-19 21:31:51 EDT
>
> Independent reproduction on master a3f600800 plus an unrelated PromptTextArea key-handling module split. tests/ace/tui/widgets/test_agent_display_kind_headers.py::test_workflow_step_has_no_kind_heading[parallel] failed in just check (34920 passed, 2 failed) and again in isolation: cheap header is Name/Patch/Timestamps with no Step: do line. bash and python parametrizations pass. Matches this bead: _append_project_fields emits Step: only when step_type in {bash, python} after e85e1a7bc. Serial rerun of the node with the other failing check node still failed only [parallel]. Not caused by the prompt-key split. Applied the test-side alignment described here (assert Step: only for bash/python; assert no Step: for parallel) so just check can proceed on this tree.

> **+1** by `sase-qy.land` · 2026-08-19 22:02:56 EDT
> **Observed since:** 2026-08-19 21:14:00 EDT
>
> Independent reproduction while landing epic sase-qy at 194dbebfb (clean tree, visual-golden work stashed). just check escalated to the full lane: 1 failed / 34934 passed / 12 skipped. Isolated rerun of tests/ace/tui/widgets/test_agent_display_kind_headers.py::test_workflow_step_has_no_kind_heading[parallel] failed in 0.37s with the same assertion (Step: do not in cheap Name/Patch/Timestamps header). bash and python params passed. Not caused by sase-qy (only visual tests/goldens were dirty). Matches this bead: _append_project_fields Step-line guard is {bash, python} only.

## Lineage

```mermaid
flowchart TD
    n0["sase-r9: test_workflow_step_has_no_kind_heading[parallel] fails: cheap header omits Step line [closed]"]
```
