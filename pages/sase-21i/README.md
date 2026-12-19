# Bead: sase-21i — test\_collect\_disk\_footprint\_attributes\_owned\_paths\_and\_strays fails when ambient CARGO\_TARGET\_DIR is large

[Bead Pages](../README.md) / sase-21i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1on--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1on.md) · **Size:** small
**Created:** 2026-12-19 12:06:32 EST

## Description

\## Bug

- **Location:** `tests/core/test_disk_footprint_inventory.py::test_collect_disk_footprint_attributes_owned_paths_and_strays (lines 28-102) and src/sase/core/disk_footprint_inventory_strays.py::_rust_recipe_targets (lines 72-76)`

Run '.venv/bin/python -m pytest tests/core/test_disk_footprint_inventory.py -k test_collect_disk_footprint_attributes_owned_paths_and_strays -q' inside an agent shell exporting CARGO_TARGET_DIR to a populated Cargo build target dir (observed 15,324 entries, failing with KeyError on home/forgotten-cargo-target after 5.08s); rerunning with 'env -u CARGO_TARGET_DIR -u CARGO_BUILD_BUILD_DIR' passes in 0.09s-0.34s.

Causes test_collect_disk_footprint_attributes_owned_paths_and_strays to fail in sase tool run check whenever an agent has populated its per-agent CARGO_TARGET_DIR (e.g. after running just install-venv against local sase-core), because _rust_recipe_targets walks the real host CARGO_TARGET_DIR under the shared 5.0s STRAY_SCAN_SECONDS InventoryScanBudget before cargo_stray_rows scans tmp_path/home. Fix: isolate CARGO_TARGET_DIR and CARGO_BUILD_BUILD_DIR in tests/_conftest_environment.py (or in the test / rust_target_rows fixture).

## Lineage

```mermaid
flowchart TD
    n0["sase-21i: test_collect_disk_footprint_attributes_owned_paths_and_strays fails when ambient CARGO_TARGET_DIR is large [open]"]
```
