# Bead: sase-dj — Resolve unrelated Symvision unused-public findings

[Bead Pages](../README.md) / sase-dj

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-1c.split\_file.src.sase.ace.tui.modals.config\_pane\_widget.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-1c.split_file.src.sase.ace.tui.modals.config_pane_widget.0/README.md)
**Created:** 2026-08-01 11:46:04 EDT · **Closed:** 2026-08-02 10:33:11 EDT

## Description

The full ✓ fmt (python)
✓ fmt (markdown)
✓ lint (keep-sorted)
✓ lint (ruff)
✓ lint (mypy)
✓ lint (pyscripts)
✓ lint (changelog)
✗ lint (symvision)
SASE_SYMVISION_BEAD_STATUS_ONLY=1 BD_COMMAND=tools/sase_bead .venv/bin/symvision src/sase --exclude-decorator gate_command_entrypoint --exclude-decorator builtin_chop 
Unused public functions/classes. Make these private if they are used only within the file they are defined. If the functions/classes are completely unused, you should delete them:
  bead_status_display_order in src/sase/bead_status_presentation.py
  bead_type_chip in src/sase/bead_type_presentation.py
  hierarchical_id_key in src/sase/ace/tui/widgets/artifacts/plans_data_sources.py
error: recipe `_lint-symvision` failed on line 273 with exit code 1 run while splitting config_pane_widget.py stopped in Symvision on three pre-existing findings outside the changed files: bead_status_display_order in src/sase/bead_status_presentation.py, bead_type_chip in src/sase/bead_type_presentation.py, and hierarchical_id_key in src/sase/ace/tui/widgets/artifacts/plans_data_sources.py. Determine whether each symbol should be private, removed, or intentionally exempted, then restore a passing Symvision check.

## Lineage

```mermaid
flowchart TD
    n0["sase-dj: Resolve unrelated Symvision unused-public findings [closed]"]
```
