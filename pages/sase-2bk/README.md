# Bead: sase-2bk — test\_numbering\_and\_drawing\_never\_touch\_the\_files fails when its file runs alone

[Bead Pages](../README.md) / sase-2bk

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-2ba.plan--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-2ba.plan.md) · **Size:** small
**Created:** 2027-01-02 02:22:50 EST

## Description

`tests/ace/tui/widgets/test_agent_display_bead_attachments.py::test_numbering_and_drawing_never_touch_the_files` fails whenever its file runs alone, and failed in one full run.

The test makes every `Path.stat` call raise. Drawing the header also calls `humanize_cl_name()`, and when the project-display cache is cold that resolves the SASE home: `cached_project_display_snapshot` -> `_projects_root` -> `sase_home` -> `assert_running_test_state_home_isolated` -> `_resolve_path(...).resolve()` -> `p.stat()`. The call has nothing to do with attachments. It passes only when an earlier test in the same process warmed that cache.

Reproduce on a clean copy of 562d3bf565:

    pytest tests/ace/tui/widgets/test_agent_display_bead_attachments.py   # 1 failed, 24 passed

Root cause: the test depends on a warm cache. Warm the project-display cache before replacing `Path.stat`, or refuse only calls for the attachment's own path.

---

\## Bug

- **Location:** `tests/ace/tui/widgets/test_agent_display_bead_attachments.py::test_numbering_and_drawing_never_touch_the_files`

pytest tests/ace/tui/widgets/test_agent_display_bead_attachments.py

Scoped and full checks fail for unrelated changes, depending on test order.

## Lineage

```mermaid
flowchart TD
    n0["sase-2bk: test_numbering_and_drawing_never_touch_the_files fails when its file runs alone [open]"]
```
