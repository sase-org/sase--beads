# Bead: sase-15j — test\_concurrent\_staging\_keeps\_manifest\_well\_formed fails under a heavily loaded just check, passes in isolation

[Bead Pages](../README.md) / sase-15j

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-14n.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-14n.land.md) · **Size:** large
**Created:** 2026-09-21 14:28:28 EDT · **Closed:** 2026-10-27 09:02:29 EDT

## Description

Proposed by phase sase-14n.12 (PROPOSED FOLLOW-UP #1), filed by the sase-14n land agent. On 2026-09-20 the recorded check run 45eb5cda0623db2456752cfd945d1ca1 (just check under heavy host load, load average 44+; 44232 passed) failed this node together with three other unrelated nodes. The phase agent reran it in isolation on the same tree and it passed. The phase diff (gate-shell continuation mode in src/sase/notification_gates/model_request.py and validation.py) does not touch this code. Observed fail rate: 1 failure under the loaded full lane, 0 in isolation.

---

\## Flake report

- **Test:** `tests/test_prompt_artifact_staging.py::test_concurrent_staging_keeps_manifest_well_formed`
- **Repro:** `.venv/bin/python -m pytest -q tests/test_prompt_artifact_staging.py`

Proposed by phase sase-14n.12 (PROPOSED FOLLOW-UP #1), filed by the sase-14n land agent. On 2026-09-20 the recorded check run 45eb5cda0623db2456752cfd945d1ca1 (just check under heavy host load, load average 44+; 44232 passed) failed this node together with three other unrelated nodes. The phase agent reran it in isolation on the same tree and it passed. The phase diff (gate-shell continuation mode in src/sase/notification_gates/model_request.py and validation.py) does not touch this code. Observed fail rate: 1 failure under the loaded full lane, 0 in isolation.

## Notes

[2026-10-27T13:02:29Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_concurrent_staging_keeps_manifest_well_formed has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-15j: test_concurrent_staging_keeps_manifest_well_formed fails under a heavily loaded just check, passes in isolation [closed]"]
```
