# Bead: sase-2ai — Artifact viewer entrypoint test loses the file name when the temp path is long

[Bead Pages](../README.md) / sase-2ai

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29z--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29z.md) · **Size:** small
**Created:** 2026-12-31 19:43:19 EST

## Description

The error panel is 80 columns wide and shortens the path, so 'artifact.pdf' is missing from it. The test should pin a wider console or a short path. sase-28i has the same kind of cause in another test.

---

\## Flake report

- **Test:** `tests/ace/tui/artifact_file_viewer/test_entrypoint.py::test_viewer_entrypoint_holds_pane_failure_until_key_then_notifies_parent`
- **Repro:** `pytest -n 10 tests/ace/tui --ignore=tests/ace/tui/widgets --ignore=tests/ace/tui/visual`

Failed once in one parallel run under ~/.cache/sase/tmp/agent-tmp/.../popen-gw0/, and passed in one serial rerun of the file on the same tree. The panel showed the path cut off as '/home/bryan/.cache/sase/tmp/agent...'.

## Lineage

```mermaid
flowchart TD
    n0["sase-2ai: Artifact viewer entrypoint test loses the file name when the temp path is long [open]"]
```
