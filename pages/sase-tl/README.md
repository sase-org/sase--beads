# Bead: sase-tl — test\_sidecar\_clone\_retries\_transient\_transport\_failures fails: monkeypatch target sase.sdd.\_store\_link.time.sleep does not exist

[Bead Pages](../README.md) / sase-tl

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-th.7--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-th.7.md) · **Size:** small
**Created:** 2026-08-25 09:53:42 EDT · **Closed:** 2026-08-27 09:38:39 EDT

## Description

`just check-full` (run during sase-th.7, the land phase of epic sase-th "Repair the red
master CI lanes") fails exactly one test out of 36846:

tests/sdd_store/test_sidecar_clone.py::test_sidecar_clone_retries_transient_transport_failures

The test does `monkeypatch.setattr("sase.sdd._store_link.time.sleep", sleeps.append)`, but
`src/sase/sdd/_store_link.py` never does `import time` — it has no `time` attribute to patch.
The retry-with-sleep logic this test exercises actually lives in `clone_sdd_store()` at
src/sase/sdd/_store_clone_ops.py:126 (`time.sleep(delay)`), which `_store_link.py` calls
through `from sase.sdd._store_clone_ops import clone_sdd_store`.

This test was added by commit 770777110 ("fix(sdd): harden remote sidecar cloning"), which
landed on master this morning (2026-08-25 07:19 EDT). It is unrelated to epic sase-th: none of
that epic's six phases (symvision cleanup, bead-notes fixtures, marker-path audit, PNG
goldens, pooled-alias cursor, CI-only test races) touch the sdd store.

Fix: repoint the monkeypatch target to `sase.sdd._store_clone_ops.time.sleep`.

---

\## CI failure

- **Node:** `tests/sdd_store/test_sidecar_clone.py::test_sidecar_clone_retries_transient_transport_failures`

Deterministic ImportError, not intermittent: monkeypatch.setattr resolves the dotted path sase.sdd._store_link.time and fails because _store_link.py never imports the time module. Reproduces on every run: .venv/bin/python -m pytest tests/sdd_store/test_sidecar_clone.py::test_sidecar_clone_retries_transient_transport_failures -v fails with ImportError: import error in sase.sdd._store_link.time: No module named 'sase.sdd._store_link.time'; 'sase.sdd._store_link' is not a package.

## Notes

[2026-08-25T15:20:22Z · sase-ti.land] ALREADY FIXED ON MASTER: commit 70a9d1015 repointed the monkeypatch to `sase.sdd._store_clone_ops.time.sleep` (tests/sdd_store/test_sidecar_clone.py:515), which is exactly the fix this bead's description proposes. Verified on master 1a96ea92b during the sase-ti epic landing: `.venv/bin/python -m pytest tests/sdd_store/test_sidecar_clone.py::test_sidecar_clone_retries_transient_transport_failures -q` -> 1 passed in 2.28s. Epic sase-ti's phases sase-ti.5 and sase-ti.6 had independently proposed this same failure as a follow-up; its land agent found it already resolved. Recommend closing unless the owner wants a regression guard.

[2026-08-27T13:38:39Z · 0eq] Stale-bead sweep 2026-08-27 (project owner asked for a review of every open task bead in sase and bob-cli). Verified at master eaf4ea891 in workspace sase_15: grep of tests/sdd_store/test_sidecar_clone.py shows the single monkeypatch target is now sase.sdd._store_clone_ops.time.sleep (line 515). Commit 70a9d1015 landed the fix; the 2026-08-25 note on this bead already recorded a passing focused run.

## +1 Evidence

> **+1** by `0de--3` · 2026-08-25 10:51:09 EDT
> **Observed since:** 2026-08-25 10:49:46 EDT
>
> Independently reproduced: .venv/bin/python -m pytest tests/sdd_store/test_sidecar_clone.py::test_sidecar_clone_retries_transient_transport_failures -x -q fails with the same ImportError. Encountered as the sole failure (1 failed, 36814 passed, 13 skipped) in just check-full run while verifying the kill_and_edit_prompt_latency.md relaunch-cleanup-barrier plan; unrelated to that TUI work.

## Lineage

```mermaid
flowchart TD
    n0["sase-tl: test_sidecar_clone_retries_transient_transport_failures fails: monkeypatch target sase.sdd._store_link.time.sleep does not exist [closed]"]
```
