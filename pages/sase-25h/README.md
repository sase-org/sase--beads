# Bead: sase-25h — After-rebase import gate cannot import modules that read package data, so it allows the push unchecked

[Bead Pages](../README.md) / sase-25h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-259.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 03:54:55 EST

## Description

Proposed by phase bead `sase-259.1.1` (note #4); filed by the `sase-259.1` land agent, who reproduced it on master aaf7844031.

`_CommittedSourceLoader` in `tools/_check_rebase_imports.py` runs modules from the committed tree but offers no resource reader. A module that reads package data while it is being imported then fails inside `importlib.resources` with `FileNotFoundError: Can't open orphan path`. The gate reports a checker bug and allows the push with nothing verified.

`custom_gate_modal.py` and `plan_approval_gate_data.py` both hit it: each calls `load_builtin_gate_defaults()` at import, which reads `default_config.yml`. The load predates the epic (it is present at 002968c3c0).

Fix direction: give the loader a `get_resource_reader` that serves package data from the committed tree, and add a test that imports a module reading package data at import time.

Separate observation from the same phase: both gate runs for its rebase also hit the 10 s `after_rebase_timeout_seconds` under host load and allowed publication. The same check took about 7 s by hand. Consider that limit while working here.

---

\## Bug

- **Location:** `tools/_check_rebase_imports.py:_CommittedSourceLoader`

In a clean worktree of master, enter `_committed_import_env(CommittedTree(repo, "HEAD^{tree}"), repo / "src")` from `tools/_check_rebase_imports.py` and run `import sase.ace.tui.modals.custom_gate_modal`. It raises `FileNotFoundError: Can't open orphan path` from `_builtin_keymaps_config` in `src/sase/ace/tui/keymaps/defaults.py`. A normal import works.


Any rebase that touches a file importing these modules is published without an import check, so a rename or import conflict can reach master unnoticed.

## Lineage

```mermaid
flowchart TD
    n0["sase-25h: After-rebase import gate cannot import modules that read package data, so it allows the push unchecked [open]"]
```
