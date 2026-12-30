# Bead: sase-28q — pytest loses the tests/test\_bead conftest fixtures when file arguments alternate between directories

[Bead Pages](../README.md) / sase-28q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.land/README.md) · **Size:** medium
**Created:** 2026-12-29 22:53:25 EST

## Description

\## Bug

- **Location:** `tests/test_bead/conftest.py fixtures (fake_cli_work_macros, project_dir) with mixed file arguments`

pytest tests/test_bead/test_epic_rearm_guard.py tests/test_agent_hijack_ledger.py tests/test_bead/test_cli_work_epic_already_running.py gives 18 passed, 2 errors: fixture 'fake_cli_work_macros' not found. With the same three files in the order ledger, already_running, guard, all 20 pass. The root cause is not known; it may be pytest's own collection of a directory that it already left.

A focused run of files from several directories reports errors that have nothing to do with the change. Workaround: pass the files in sorted order.

## Lineage

```mermaid
flowchart TD
    n0["sase-28q: pytest loses the tests/test_bead conftest fixtures when file arguments alternate between directories [open]"]
```
