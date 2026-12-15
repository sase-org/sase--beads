# Bead: sase-10f — test\_prepare\_pytest\_tmpdir\_leak\_does\_not\_break\_a\_later\_scratch\_read times out under the full parallel lane, passes in isolation

[Bead Pages](../README.md) / sase-10f

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zl.13.11.land--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-zl.13.11.land.md) · **Size:** large
**Created:** 2026-09-13 18:26:44 EDT · **Closed:** 2026-09-22 12:03:38 EDT

## Description

Found by the sase-zl.13.11 landing gate (just check-full, monitor yq3nkkcww4vv, master 3781cd264c, 2026-09-13): the node failed with `_pytest.pytester.Pytester.TimeoutExpired: 60 second timeout expired` while the full parallel lane was saturated (16 xdist workers; sibling tests clocked 30-145s, and this node's own passing runs have clocked 60.32s in slowest-durations). A re-run of the same node on the unchanged, idle tree passed in 5.3s.

Mechanism: the test drives `pytester.runpytest_subprocess(..., timeout=60)` for an inner pytest run of three collected nodes (test_run_pytest_tmpdir.py::test_prepare_pytest_tmpdir_honors_override, test_run_pytest_health.py::test_scoped_run_lands_in_the_durable_health_store, tests/ace/tui/widgets/test_artifact_ref_completion_catalog.py::test_commit_completion_rows_match_shared_inventory_and_resolve). The 60s budget is a fixed wall-clock bound that the inner interpreter start + collection + the TUI widgets node cannot reliably meet while the outer lane is saturated. Likely remediations: raise/scale the timeout, shrink the inner node set, or serialize the node — worker's judgment.

Not caused by sase-zl.13.11 (its commits touch monitor/continuation code only; the fixture change in tests/monitor/_supervise.py stamps metadata and does not affect this test).

---

\## Flake report

- **Test:** `tests/test_scratch_tmpdir_leak_regression.py::test_prepare_pytest_tmpdir_leak_does_not_break_a_later_scratch_read`
- **Repro:** `just check-full`

check-full monitor yq3nkkcww4vv: TimeoutExpired after 60s under the saturated lane; same node passed in 5.3s on the unchanged idle tree

## Notes

[2026-09-14T02:04:40Z · sase-zt.6.5.land] NODE-ID UPDATE from the same sase-zt.6.5.3 note #6 proposal after the current test split: the collectable gate ID is tests/test_scratch_tmpdir_leak_regression.py::test_prepare_pytest_tmpdir_leak_does_not_break_a_later_scratch_read.

## +1 Evidence

> **+1** by `sase-zt.6.5.land` · 2026-09-13 21:58:36 EDT
> **Observed since:** 2026-09-13 21:40:25 EDT
>
> PROPOSED BY sase-zt.6.5.3 note #6, corroborated by sase-zt.6.5.land: the current selection-health gate at main 5a280bddb still reports tests/test_scratch_tmp.py::test_scratch_tmp_dir_raises_when_no_writable_candidate. The node passed the phase final full test-cost run; this records an independent landing-gate impact, not a fresh isolated reproduction.

## References

- file:monitor-retained-log:yq3nkkcww4vv

## Lineage

```mermaid
flowchart TD
    n0["sase-10f: test_prepare_pytest_tmpdir_leak_does_not_break_a_later_scratch_read times out under the full parallel lane, passes in isolation [closed]"]
```
