# Bead: sase-248 — After-rebase import gate skips verification when the rebased commit moves or deletes a file upstream just added

[Bead Pages](../README.md) / sase-248

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-246--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-246.md) · **Size:** small
**Created:** 2026-12-23 18:21:40 EST

## Description

`_collect_context` in `src/sase/workflows/commit/rebase_gate_coordinator.py` joins the
local (`merge_base..old_head`) and upstream (`merge_base..upstream_tip`) change lists
into `changed_paths`. A file that upstream adds and the rebased commit then renames or
deletes stays in that union as `added` (from the upstream half), although the final
tree no longer has it.

`tools/_check_rebase_imports.py` skips only entries whose kind is `deleted`
(`_SKIP_CHANGE_KINDS`), so `_changed_python_paths` keeps the stale path and
`CommittedTree._lookup` raises `CheckerError: <path> does not resolve to one entry in
committed tree <tree>`. The gate treats that as an infrastructure error and allows
publication with no import verified.

Likely fix: ignore changed paths that are absent from the committed tree (they are
deleted as far as the final tree is concerned), and add a regression test for a file
added upstream and renamed by the rebased commit.

---

\## Bug

- **Location:** `tools/_check_rebase_imports.py:_changed_python_paths and src/sase/workflows/commit/rebase_gate_coordinator.py:_collect_changed_paths callers`

Upstream commit c75fce7073 added src/sase/ace/tui/widgets/prompt_panel/_hanging_text.py. The rebased commit (650e4e4a98) moved it to src/sase/hanging_text.py. sase stitch create --resume then logged 'after-rebase hook reported an infrastructure error; allowing publication' twice, once per rebase (trees 87152b2876 and 17b6142cf4), each naming the moved path. Any file added in merge_base..upstream_tip and renamed or deleted by the rebased commit takes the same path.

The rebased tree is published with no import check, so a rename/import conflict can reach master unnoticed.

## Lineage

```mermaid
flowchart TD
    n0["sase-248: After-rebase import gate skips verification when the rebased commit moves or deletes a file upstream just added [open]"]
```
