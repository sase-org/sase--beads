# Bead: sase-bt — Fix xdist flake in artifact modal copy shortcut

[Bead Pages](../README.md) / sase-bt

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bt`
**Created:** 2026-07-31 09:02:38 EDT · **Closed:** 2026-07-31 13:21:32 EDT

## Description

Discovered while verifying sase-bn. tests/ace/tui/modals/test_artifact_files_modal_copy.py::test_artifact_file_modal_y_copies_highlighted_markdown_contents_and_stays_open failed in the 22-worker non-visual suite because pressing y never invoked the mocked clipboard function (copied stayed empty), but passed immediately when rerun in isolation. Reproduce the scheduling/timing dependence and make the Textual interaction deterministic.

## Lineage

```mermaid
flowchart TD
    n0["sase-bt: Fix xdist flake in artifact modal copy shortcut [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bt](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bt/README.md) | [sase-bt](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a633a29`](https://github.com/sase-org/sase/commit/a633a29ed47e4ad73727630d748b1dc6c0e8a478) | test(tui): await artifact clipboard delivery | [sase-bt](README.md) | 2026-07-31 09:55:14 EDT |
