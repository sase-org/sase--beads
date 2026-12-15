# Bead: sase-u2 — test\_ensure\_recovers\_unpublished\_lock\_holder\_after\_grace fails under just check's full parallel lane, passes in isolation

[Bead Pages](../README.md) / sase-u2

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-tw.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-tw.land.md) · **Size:** large
**Created:** 2026-08-25 21:41:37 EDT · **Closed:** 2026-09-18 12:14:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j7][1] | in-progress epic fixing the process-global state leak class that produces this failure shape; check it before treating this node as an isolated defect |
| related | [bead:sase-sw][2] | same axe lock-recovery family and the same full-lane/pass-in-isolation shape, but a different node in a different file; read together before designing a fix |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sw/README.md

<!-- sase:links:end -->

## Description

Proposed by epic phase bead sase-tw.6 (PROPOSED FOLLOW-UP note #4) while that phase
verified the Textual-free artifact-link derivation module. The node failed only inside
`just check`'s full parallel scoped run and passed on an isolated rerun of the same
unchanged tree, so it is an intermittent full-lane failure rather than a regression
from that phase's diff (which added only `src/sase/artifact_links/derive/` and a
feature-flag registry entry).

Routed here by the sase-tw land agent. The sibling node reported in the same follow-up,
`tests/test_models_panel_edit_outcomes.py::test_on_alias_edited_offers_commit_when_in_repo`,
is already tracked by in-progress task sase-oh and was recorded there as a note instead.

The nearest existing bead, sase-sw, covers a different node in a different file
(`tests/test_axe_outage_incident_regressions.py::TestLeakedOrchestratorIncidentRegression::test_ensure_recovers_wedged_lock_and_restarts_axe`).
Same subsystem and same outward shape, but a different node and a different assertion,
so this is filed per-node rather than corroborated onto sase-sw.

---

\## Flake report

- **Test:** `tests/test_axe_process_start.py::test_ensure_recovers_unpublished_lock_holder_after_grace`
- **Repro:** `.venv/bin/python -m pytest -q tests/test_axe_process_start.py::test_ensure_recovers_unpublished_lock_holder_after_grace`

Observed once on 2026-08-25 by phase agent sase-tw.6 on master at 7015c7938: failed
inside `just check`'s escalated full parallel pytest lane, then passed on an isolated
rerun of the same tree. Fail rate from that single observation is 1 of 1 parallel runs
and 0 of 1 serial runs; it has not been shown to reproduce serially. The land agent did
not re-run the full lane, so this record carries the phase agent's observation rather
than a second independent reproduction.

## Lineage

```mermaid
flowchart TD
    n0["sase-u2: test_ensure_recovers_unpublished_lock_holder_after_grace fails under just check's full parallel lane, passes in isolation [closed]"]
```
