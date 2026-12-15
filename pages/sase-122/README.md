# Bead: sase-122 — Update stale config-test node ID in proc environment isolation fixture

[Bead Pages](../README.md) / sase-122

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11e.8.6.5.4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-11e.8.6.5.4.land.md) · **Size:** small
**Created:** 2026-09-17 08:21:00 EDT · **Closed:** 2026-10-26 13:51:18 EDT

## Description

Proposed by sase-11e.8.6.5.4.5 note #1 while accepting the routine/job epic. Unrelated commit 99764a3fc7 split tests/test_config.py into focused files but left tests/test_proc_env_isolation.py::_SASE_ML_FILE_FAMILIES pointing at tests/test_config.py::test_deep_merge_list_concatenation. The test now lives in tests/test_config_merge.py. At 4e9278048a the land agent independently reproduced the exact node failure with the published sase-core-rs 0.34.41 wheel: nested pytest collects 0 items and errors because the old file is absent. Correct the hardcoded node ID and rerun the outer isolation test; preserve its inherited SASE_PROC_* and SASE_ML_FILE assertions. Search across all task statuses and the recent-week sweep found no duplicate; active epic inventory has no causal owner for this mechanical test split.

---

\## CI failure

- **Node:** `tests/test_proc_env_isolation.py::test_sase_ml_file_families_ignore_inherited_live_proc_env`

Deterministic stale pytest node ID after commit 99764a3fc7 moved the test to tests/test_config_merge.py; reproduced independently at landing, matching acceptance monitor m3mx0kg9fs18. Nested pytest errors file or directory not found and collects zero tests.

## Notes

[2026-09-18T21:56:32Z · sase-11l.land] LANDING TRIAGE for proposing bead sase-11l.5.1.2.1.2 note #1: fa61906da tests/test_proc_env_isolation.py now references tests/test_config_merge.py::test_deep_merge_list_concatenation (fixed in 88175f34f). The exact inherited-live-proc-env test passed in the 77-test hold landing audit. Decline duplicate work; no current failure is claimed.

[2026-10-26T17:51:18Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 88175f34f retargeted the node id to tests/test_config_merge.py; tests/test_proc_env_isolation.py::test_sase_ml_file_families_ignore_inherited_live_proc_env passes on HEAD (1 passed).

## Lineage

```mermaid
flowchart TD
    n0["sase-122: Update stale config-test node ID in proc environment isolation fixture [closed]"]
```
