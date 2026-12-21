# Bead: sase-226 — test\_proc\_reap\_preserves\_pruned\_effects\_when\_orphan\_sweep\_fails flakes under pytest -n 4

[Bead Pages](../README.md) / sase-226

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21s.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21s.land/README.md) · **Size:** large
**Created:** 2026-12-21 15:02:42 EST

## Description

\## Flake report

- **Test:** `tests/core/test_disk_footprint_reap.py::test_proc_reap_preserves_pruned_effects_when_orphan_sweep_fails`
- **Repro:** `.venv/bin/python -m pytest -q -n 4 tests/core/test_disk_footprint_reap.py tests/test_managed_tmp_reaper.py`

Proposed by sase-21s.5 note #4 (research-sidecar phase of epic sase-21s, 2026-12-21).

- It failed once in a `pytest -n 4` run of the managed_tmp_reaper-related tests during sase-21s.5's
  verification. It passed when run alone twice, and on the identical parallel rerun.
- Land agent sase-21s.land: 0 failures in 3 reruns of
  `pytest -n 4 tests/core/test_disk_footprint_reap.py tests/test_managed_tmp_reaper.py tests/core/test_git_mirror_cache_maintenance.py`
  on SASE e5749d15ae (33 passed each).
- Observed fail rate: about 1 in 6 parallel runs, and 0 serial. The test calls
  `proc_runtime_reap_step` directly with `prune_procs` and the orphan sweep monkeypatched. It
  does not touch the git-mirror reap step that sase-21s.6 added, so no causal link to that epic.

## Lineage

```mermaid
flowchart TD
    n0["sase-226: test_proc_reap_preserves_pruned_effects_when_orphan_sweep_fails flakes under pytest -n 4 [open]"]
```
