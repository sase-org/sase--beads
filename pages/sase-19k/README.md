# Bead: sase-19k — test\_palette\_tip\_marker\_write\_runs\_off\_loop fails under the loaded diff-scoped lane, passes in isolation

[Bead Pages](../README.md) / sase-19k

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.1p.f0` · **Size:** large
**Created:** 2026-09-25 13:24:21 EDT · **Closed:** 2026-10-27 09:02:46 EDT

## Description

Observed 2026-09-25 at master ea25ee2bf plus an unrelated TUI diff in the sase_16 workspace. It failed once in a full diff-scoped 'just test-scoped' run (47440 passed, 6 failed, 33 min wall) and then passed when run alone with '-p no:xdist -p no:randomly'. Fail rate: 1 failure in 1 scoped-lane run; 0 failures in isolation. The failure depends on host load rather than the code under test, so this reproduces only in the parallel lane, not serially. It also failed once in a 4-test batch run while the host was busy, then passed 7 of 7 solo reruns. The test waits on the off-loop marker write with page.wait_for, which times out under load. The test was added by ea25ee2bf (move tip marker write off loop).

---

\## Flake report

- **Test:** `tests/ace/tui/command_line/test_policy_io.py::test_palette_tip_marker_write_runs_off_loop`
- **Repro:** `just test-scoped (fails under load); pytest -p no:xdist -p no:randomly tests/ace/tui/command_line/test_policy_io.py::test_palette_tip_marker_write_runs_off_loop (passes)`

Observed 2026-09-25 at master ea25ee2bf plus an unrelated TUI diff in the sase_16 workspace. It failed once in a full diff-scoped 'just test-scoped' run (47440 passed, 6 failed, 33 min wall) and then passed when run alone with '-p no:xdist -p no:randomly'. Fail rate: 1 failure in 1 scoped-lane run; 0 failures in isolation. The failure depends on host load rather than the code under test, so this reproduces only in the parallel lane, not serially. It also failed once in a 4-test batch run while the host was busy, then passed 7 of 7 solo reruns. The test waits on the off-loop marker write with page.wait_for, which times out under load. The test was added by ea25ee2bf (move tip marker write off loop).

## Notes

[2026-09-25T17:25:12Z · 1p.f0] CORRECTION: the 'while the host was busy' remark about the 4-test batch is unsupported; the scoped lane had already finished, so load at that moment was not measured. The test failed twice in total (once in the scoped lane, once in a 4-test batch) and passed 7 of 7 solo reruns. The load attribution and the wait_for-timeout mechanism are inferences, not observed; the scoped run's failure output was not retained.

[2026-10-27T13:02:46Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_palette_tip_marker_write_runs_off_loop has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-19k: test_palette_tip_marker_write_runs_off_loop fails under the loaded diff-scoped lane, passes in isolation [closed]"]
```
