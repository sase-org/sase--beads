# Bead: sase-1lt — CI Telemetry is never green: its contention-test job's 26-worker soak is killed by a runner shutdown signal ~30 min in, every run

[Bead Pages](../README.md) / sase-1lt

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lh.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.land.md) · **Size:** large
**Created:** 2026-10-16 16:38:13 EDT · **Closed:** 2026-10-26 14:00:22 EDT

## Description

The CI Telemetry workflow (`.github/workflows/telemetry.yml`) has never been green. Epic sase-1lh's plan named it as a known non-blocker (its "leak gate") for its lander to triage. It is not a ci_watch gate.

Evidence from the five newest runs (sase-1lh lander, 2026-10-16):
- **contention-test** fails every run the same way. `SASE_CONTENTION_REPEAT=1 just test-contention` starts "contention soak: 1 repeat(s), 26 workers, dist=worksteal". About 30.5 minutes later the job ends with `##[error]The runner has received a shutdown signal`, followed by dozens of "Terminate orphan process" lines.
  - Runs 38936218963 (17:10→17:41Z), 38897054463 (12:09→12:40Z), and 38854116337 (05:18→05:49Z) all show this.
  - The job's `timeout-minutes` is 90, so this is not the workflow timeout. The cause is likely the hosted runner being killed for resources (memory or process count) under 26 xdist workers. Unproven.
- **coverage-contexts** fails or passes with the ordinary test reds of its SHA. Run 38936218963 failed on the four docs regressions that c0ac5e5f56 has since fixed, plus a timing flake: tests/continuation/test_monitor_result.py::test_persist_monitor_result_waits_for_a_starter_still_finalizing (`assert 2.60 < 2.0`).
- **test-cost** is cancelled or fails alongside them.

Next steps:
1. Find out why the runner is shut down. Check the contention-records artifact and runner memory, then try fewer workers.
2. Make the contention harness fit a hosted runner, or move it to a larger runner.
3. Decide whether any of the job's results should gate anything.

---

\## Bug

- **Location:** `.github/workflows/telemetry.yml contention-test (just test-contention, SASE_CONTENTION_REPEAT=1, 26 workers)`

gh run view 38936218963 --repo sase-org/sase (also 38897054463, 38854116337): contention-test ends with 'The runner has received a shutdown signal' ~30.5 min after the soak starts.

CI Telemetry's telemetry and contention evidence is never produced; the red workflow is noise that agents keep re-triaging.

## Notes

[2026-10-26T18:00:22Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): DUPLICATE of sase-11b: both report the scheduled contention-test soak (26 workers, now in .github/workflows/telemetry.yml) being killed by 'The runner has received a shutdown signal' ~22-31 min in on every run, i.e. the lane does not fit the hosted runner. Fresh runs 40332111568 (2026-10-26) and 40213624649 still show it. sase-11b is the older bead; this bead's test-cost 180-min cancellation is the test-cost budget scope of sase-j0.

## Lineage

```mermaid
flowchart TD
    n0["sase-1lt: CI Telemetry is never green: its contention-test job's 26-worker soak is killed by a runner shutdown signal ~30 min in, every run [closed]"]
```
