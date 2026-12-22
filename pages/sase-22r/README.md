# Bead: sase-22r — Disk footprint inventory tests measure the host Git mirror cache when XDG\_CACHE\_HOME is set

[Bead Pages](../README.md) / sase-22r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-22l.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.land/README.md) · **Size:** small
**Created:** 2026-12-21 22:01:36 EST

## Description

Proposed by sase-22l.1 note 3; reproduced by the sase-22l land agent on master 09ca987b92.

`disk_footprint_inventory_rows.py` calls `mirror_cache_roots()`, which reads `$XDG_CACHE_HOME` directly (src/sase/workspace_provider/_git_mirror_store.py). The test sandbox redirects HOME, SASE_HOME and XDG_CONFIG_HOME but not XDG_CACHE_HOME, so on a host that exports it the inventory tests measure the real Git mirror cache. The mirror rows arrived in cec47d6a90 (epic sase-21s, closed).

Fix: isolate XDG_CACHE_HOME in tests/_conftest_environment.py, next to XDG_CONFIG_HOME, or stub both `mirror_cache_roots()` paths in the inventory fixtures.

---

\## Bug

- **Location:** `tests/core/test_disk_footprint_inventory.py; tests/_conftest_environment.py; src/sase/core/disk_footprint_inventory_rows.py`

With a populated `~/.cache/sase/git-mirrors/v1`, run `XDG_CACHE_HOME=$HOME/.cache .venv/bin/python -m pytest -q tests/core/test_disk_footprint_inventory.py`. Three tests fail every time: test_overlapping_workspace_and_primary_rows_count_once, test_unattributed_row_reports_df_gap_when_coverage_partial and test_unattributed_row_names_unmeasured_owners. With XDG_CACHE_HOME unset, all 15 pass.


just check fails for agents on hosts that export XDG_CACHE_HOME and have a populated mirror cache.

## Lineage

```mermaid
flowchart TD
    n0["sase-22r: Disk footprint inventory tests measure the host Git mirror cache when XDG_CACHE_HOME is set [open]"]
```
