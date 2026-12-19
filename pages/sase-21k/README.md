# Bead: sase-21k — Lean-wait import firewall tests fail on distro Python due to sitecustomize

[Bead Pages](../README.md) / sase-21k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-20d.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.land/README.md) · **Size:** small
**Created:** 2026-12-19 14:34:43 EST

## Description

Proposed by sase-20d.1 (note #1), sase-20d.2 (note #4), and sase-20d.6 (note #2), and independently reproduced 2/2 on clean HEAD 58138de7af. Both tests/test_run_agent_lean_wait_contract.py::test_lean_waiter_import_firewall and test_ready_marker_leaf_is_stdlib_only fail with Extra items in the left set: {'sitecustomize'} because Ubuntu/Debian /usr/lib/python3.12/sitecustomize.py is imported during subprocess startup and _non_stdlib_modules() only filters __editable__, _distutils_hack, and _virtualenv (and does not pass -S or ignore distro sitecustomize). Suggested fix: ignore distro sitecustomize in _non_stdlib_modules (or launch the probe with -S / confirm sitecustomize is stdlib-path-resident).

---

\## CI failure

- **Node:** `tests/test_run_agent_lean_wait_contract.py::test_lean_waiter_import_firewall`

Reproduces 100% deterministically on clean master (58138de7af) in both isolated pytest (2 failed in 8.72s) and full ToolRun 7c4e48a4ec9228427f3407c4a5041623 whenever the venv runs on Ubuntu distro Python with /usr/lib/python3.12/sitecustomize.py.

## Lineage

```mermaid
flowchart TD
    n0["sase-21k: Lean-wait import firewall tests fail on distro Python due to sitecustomize [open]"]
```
