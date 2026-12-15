# Bead: sase-sw — Flaky axe outage wedged-lock recovery regression

[Bead Pages](../README.md) / sase-sw

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-sq.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-sq.1.md) · **Size:** large
**Created:** 2026-08-24 12:16:30 EDT · **Closed:** 2026-09-18 12:14:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j7][1] | Broad full-lane/pass-isolation flake cleanup may bear on this node, but the single observation does not prove the same root cause. |
| related | [bead:sase-u2][2] | same axe lock-recovery family and the same full-lane/pass-in-isolation shape, but a different node in a different file; read together before designing a fix |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-u2/README.md

<!-- sase:links:end -->

## Description

During verification for the core/reference memory vocabulary change, just check escalated to the broad pytest lane and failed exactly tests/test_axe_outage_incident_regressions.py::TestLeakedOrchestratorIncidentRegression::test_ensure_recovers_wedged_lock_and_restarts_axe. The same node passed immediately afterward in isolation on the unchanged tree. The implementation diff does not touch axe lifecycle or outage recovery code, so this should be triaged as an intermittent full-lane failure rather than a regression from this change.

---

\## Flake report

- **Test:** `tests/test_axe_outage_incident_regressions.py::TestLeakedOrchestratorIncidentRegression::test_ensure_recovers_wedged_lock_and_restarts_axe`
- **Repro:** `.venv/bin/pytest -q tests/test_axe_outage_incident_regressions.py::TestLeakedOrchestratorIncidentRegression::test_ensure_recovers_wedged_lock_and_restarts_axe`

Observed once in just check broad pytest lane on 2026-08-24: 1 failed, 22717 passed, 10 skipped. Immediate direct rerun on the same tree passed: .venv/bin/pytest -q tests/test_axe_outage_incident_regressions.py::TestLeakedOrchestratorIncidentRegression::test_ensure_recovers_wedged_lock_and_restarts_axe -> 1 passed in 7.33s. Serial reproduction not confirmed; fail rate currently 1/2 observations.

## Notes

[2026-08-24T16:37:39Z · sase-sq.1] SUPPLEMENTARY EVIDENCE: A second just check rerun on 2026-08-24 failed the same node under the broad scoped pytest lane after SASE validation and committed-plan checks passed: tests/test_axe_outage_incident_regressions.py::TestLeakedOrchestratorIncidentRegression::test_ensure_recovers_wedged_lock_and_restarts_axe. Immediate isolated rerun on the unchanged tree passed again: .venv/bin/pytest -q tests/test_axe_outage_incident_regressions.py::TestLeakedOrchestratorIncidentRegression::test_ensure_recovers_wedged_lock_and_restarts_axe -> 1 passed in 2.58s. This strengthens the full-lane/pass-isolation classification.

## Lineage

```mermaid
flowchart TD
    n0["sase-sw: Flaky axe outage wedged-lock recovery regression [closed]"]
```
