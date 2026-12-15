# Bead: sase-1s8 — test\_owner\_switch\_preserves\_per\_owner\_drafts times out in Telemetry coverage-contexts, passes on other hosted runs

[Bead Pages](../README.md) / sase-1s8

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1s7.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1s7.land.md) · **Size:** large
**Created:** 2026-11-11 03:13:50 EST · **Closed:** 2026-11-17 11:03:39 EST

## Description

\## Flake report

- **Test:** `tests/ace/tui/modals/test_new_project_create_flow.py::test_owner_switch_preserves_per_owner_drafts`
- **Repro:** `gh workflow run telemetry.yml -R sase-org/sase --ref master (coverage-contexts job)`

Proposed by phase bead sase-1s7.5 (note #11, 2026-11-11) and filed by the sase-1s7 land agent.

- FAIL: CI Telemetry run 42949481249, coverage-contexts job 130295013754, at master 1a5bb8097b. `wait_for` timed out after 60s; 60517 passed, 1 failed.
- PASS: coverage-contexts succeeded at 1df3ade04d on 42897324688 and 42933587314, and at b0f947b91d on 42966178009 (job 130348282153). That job ran for 1h20m. The test file is unchanged between these SHAs.
- Fail rate: 1 of 4 hosted coverage-contexts runs. It was not reproduced serially; no local run was attempted.
- The lane runs coverage contexts under xdist on a 2-CPU hosted runner, so the 60s semantic wait runs under heavy tracer overhead.
- Root cause is unknown. Lead: find which semantic state the owner-switch `wait_for` waits on, and whether the draft restore completes asynchronously after the owner switch under tracer load.
- Do not raise the 60s wait.

---

\## Flake report

- **Test:** `tests/ace/tui/modals/test_new_project_create_flow.py::test_owner_switch_preserves_per_owner_drafts`
- **Repro:** `gh workflow run telemetry.yml -R sase-org/sase --ref master (coverage-contexts job)`

Proposed by phase bead sase-1s7.5 (note #11, 2026-11-11) and filed by the sase-1s7 land agent.

- FAIL: CI Telemetry run 42949481249, coverage-contexts job 130295013754, at master 1a5bb8097b. `wait_for` timed out after 60s; 60517 passed, 1 failed.
- PASS: coverage-contexts succeeded at 1df3ade04d on 42897324688 and 42933587314, and at b0f947b91d on 42966178009 (job 130348282153). That job ran for 1h20m. The test file is unchanged between these SHAs.
- Fail rate: 1 of 4 hosted coverage-contexts runs. It was not reproduced serially; no local run was attempted.
- The lane runs coverage contexts under xdist on a 2-CPU hosted runner, so the 60s semantic wait runs under heavy tracer overhead.
- Root cause is unknown. Lead: find which semantic state the owner-switch `wait_for` waits on, and whether the draft restore completes asynchronously after the owner switch under tracer load.
- Do not raise the 60s wait.

## Notes

[2026-11-17T16:03:39Z · 1dg] Backlog triage: duplicate of sase-1pd, which is older, lists test_owner_switch_preserves_per_owner_drafts, and owns its baseline line. This bead's 2026-11-11 Telemetry evidence (60s wait_for timeout, 1 failure in 4 runs) is noted on sase-1pd.

## Lineage

```mermaid
flowchart TD
    n0["sase-1s8: test_owner_switch_preserves_per_owner_drafts times out in Telemetry coverage-contexts, passes on other hosted runs [closed]"]
```
