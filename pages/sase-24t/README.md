# Bead: sase-24t — A bead action that fails in the TUI says nothing

[Bead Pages](../README.md) / sase-24t

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-249.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 07:43:18 EST

## Description

Proposed by sase-249.1.4 (note 1) and checked by the sase-249.1 land agent on
7ee70b9fa2. It is older than that epic.

When a bead action on the TUI's Beads pane fails, nothing tells the person. The dialog
closes, the list refreshes, and the bead is unchanged.

`_on_session_worker_completed` in `_proc_action_completion.py` passes a failed result
only to the caller's `on_complete`, and shows nothing itself. The two callers for beads
ignore it:

- `completed` in `_submit_bead_close` (`_artifacts_beads_mutations.py`) looks at
  `completion.success` only to stop agents.
- `completed` in `_submit_beads_task` (`_artifacts_beads_common.py`) names its argument
  `_completion` and drops it. Reopen, status, note and the other bead mutations use it.

Fix: when `completion.success` is false, notify with `completion.error or
completion.message` and severity `error`, in one shared helper that both callers use.
Add a test for a refused close and for one other mutation.

---

\## Bug

- **Location:** `src/sase/ace/tui/actions/_artifacts_beads_mutations.py::_submit_bead_close and _artifacts_beads_common.py::_submit_beads_task`

In the TUI, open the Beads pane, select a bead with an open child, close it as canceled without ticking the force box. The dialog closes, no message appears, and the bead stays open.

A person thinks a bead was closed or canceled, and its agents keep running.

## Lineage

```mermaid
flowchart TD
    n0["sase-24t: A bead action that fails in the TUI says nothing [open]"]
```
