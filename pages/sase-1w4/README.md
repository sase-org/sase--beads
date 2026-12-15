# Bead: sase-1w4 — Cancelling the Prompt Inputs panel after g\<enter\> silently loses the submitted pane

[Bead Pages](../README.md) / sase-1w4

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.78.final` · **Size:** medium
**Created:** 2026-12-01 16:17:00 EST · **Closed:** 2026-12-01 21:36:03 EST

## Description

Submitting a single pane from a multi-pane prompt stack (`g<enter>` or the submit
chooser's `c` / "Submit current") removes that pane from the stack and rebuilds the
composer BEFORE the Prompt Inputs panel (`InputCollectionModal`) opens. If the user
then cancels the panel with Esc, nothing restores the pane: its text is silently gone
from the composer (only recoverable by retyping; no stash or history row is written on
that path).

Root cause: `_commit_prepared_submission()` in
`src/sase/ace/tui/widgets/_prompt_input_bar_submission_actions.py` (~line 377) calls
`self._stack.remove_selected()` and `self._rebuild_stack(...)` for the
`selected_pane` shape before posting `Submitted(keep_bar=True)`; the app only then runs
`_finish_agent_launch`, which may push `InputCollectionModal`
(`src/sase/ace/tui/actions/agent_workflow/_launch_prompt_inputs.py`). The cancel
callback (`_after(None)`) toasts "Input collection cancelled" and never restores the
pane. Whole-bar / whole-stack submissions do not have this problem because the bar
stays mounted until launch acceptance.

Found independently by three researchers of the research.78 swarm (consolidated report:
research:202612/composer_placeholder_fill_keymap/composer_placeholder_fill_keymap__final.md,
sections 1 and 6); one researcher reproduced the removal order with a minimal harness
around the real `_commit_prepared_submission`, and the lead re-read the removal order
on master `034684b79e`. The existing test
`tests/ace/tui/widgets/test_prompt_stack_submit_cancel.py::test_g_enter_submits_selected_pane_and_keeps_bar`
pins the removal half (pane gone right after `g<enter>`) without covering the
cancel-restore half.

Recommended fix (from the consolidated report): defer `remove_selected()` for the
`selected_pane` shape until launch acceptance (`_accept_resolved_launch` in
`_launch_submission.py`), threading origin bar / generation / item id through the
`Submitted` message the way `HistoryRequested` already does, and update the test
expectations pinning the current synchronous removal. The planned
placeholder-fill-without-launch feature depends on this fix, but the data loss is
user-visible today independent of that feature.

---

\## Bug

- **Location:** `src/sase/ace/tui/widgets/_prompt_input_bar_submission_actions.py:_commit_prepared_submission (~377)`

In the ACE TUI composer, create a two-pane prompt stack where the selected pane contains a raw <placeholder>; press g<enter> (or Enter then "c" in the submit chooser) so the Prompt Inputs panel opens; press Esc. The submitted pane is gone from the composer and nothing restores it.

Any multi-pane composer user who starts a selected-pane submit and cancels at input collection loses that pane's draft text with no recovery (no stash row, no history row).

## Notes

[2026-12-02T02:36:03Z · sase-1w8.land] Superseded by sase-1w8.1 (commit 82bb79ecb4, 'defer selected-pane removal until launch acceptance'). g<enter>/chooser-current now posts Submitted with a PromptSubmissionOrigin and leaves the pane mounted; consume_submitted_pane removes it only after _accept_resolved_launch. Prompt Inputs cancel, PromptInputError, and project-tag preflight rejection keep the pane. Regression tests test_g_enter_defers_pane_removal_until_consume, test_selected_pane_placeholder_cancel_does_not_consume, test_project_tag_preflight_rejection_does_not_consume, test_input_error_does_not_consume, and test_consume_submitted_pane_noop_when_stack_replaced passed on master 458090dfcd during the sase-1w8 landing.

## References

- research:202612/composer\_placeholder\_fill\_keymap/composer\_placeholder\_fill\_keymap\_\_final.md

## Lineage

```mermaid
flowchart TD
    n0["sase-1w4: Cancelling the Prompt Inputs panel after g&lt;enter&gt; silently loses the submitted pane [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w8.land][1] | Recent task appears to be the bug sase-1w8.1 pane-lifecycle fixed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.land/README.md

<!-- sase:referenced-by:end -->
