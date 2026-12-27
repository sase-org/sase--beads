# Bead: sase-25e — Importing beads\_data\_models first raises a circular ImportError, so the after-rebase import gate gives up and allows the push

[Bead Pages](../README.md) / sase-25e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.1/README.md) · **Size:** small
**Created:** 2026-12-26 21:43:17 EST

## Description

`sase.ace.tui.widgets.artifacts.beads_data_models` imports the `sase.ace.tui.relations` package at line 8. That package's `__init__.py` (line 11) imports `relations/beads.py`, whose line 11 imports `BeadsSnapshot` and `ProjectBead` back from the half-loaded `beads_data_models`. So the import only works when `sase.ace.tui.relations` is loaded first. The app happens to do that, which hides the cycle.

Found while resuming a rebased stitch for `sase-252.1.5.1.1`. The after-rebase gate (`tools/check_rebase_imports`) imported `sase.ace.tui.actions._artifacts_beads_issue_actions` in a fresh process and hit the cycle. It reported an infrastructure error and allowed publication. The rebased commit did not cause it: the same import fails at `5c58809732`, `73f7344c09` and `f599d1b7f5`. The edge in `relations/beads.py` dates from `708c254523` (2026-08-16).

Fix direction: make the two modules load in either order, for example by breaking one of the two module-level imports. Add a test that imports `beads_data_models` first in a fresh interpreter.

---

\## Bug

- **Location:** `src/sase/ace/tui/widgets/artifacts/beads_data_models.py:8 <-> src/sase/ace/tui/relations/beads.py:11`

From a sase checkout at `f599d1b7f5`:

\```bash
.venv/bin/python -c "import sase.ace.tui.widgets.artifacts.beads_data_models"
\```

It raises `ImportError: cannot import name 'BeadsSnapshot' from partially initialized module`. `sase.ace.tui.actions._artifacts_beads_issue_actions` fails the same way. Importing `sase.ace.tui.relations` or `sase.ace.tui.app` in a fresh process works.


An after-rebase gate run that imports one of these modules first stops with an infrastructure error and lets the push through, so a real import conflict in the same rebase can reach master unnoticed. The running TUI is not affected.

## Lineage

```mermaid
flowchart TD
    n0["sase-25e: Importing beads_data_models first raises a circular ImportError, so the after-rebase import gate gives up and allows the push [open]"]
```
