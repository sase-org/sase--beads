# Bead: sase-1g3 — test\_candidates\_fast\_path\_child\_cpu\_budget\[snippet\] exceeds 250ms CPU under the full parallel lane

[Bead Pages](../README.md) / sase-1g3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.50--7` · **Size:** large
**Created:** 2026-10-04 14:17:48 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-pg][1] | sibling completion-candidates budget flake on wall-clock rather than child CPU |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pg/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/main/test_completion_candidates_contract.py::test_candidates_fast_path_child_cpu_budget[snippet]`
- **Repro:** `.venv/bin/pytest tests/main/test_completion_candidates_contract.py::test_candidates_fast_path_child_cpu_budget -q --tb=line`

Child CPU budget is 250.0 ms. Under the full parallel `just check` lane it failed with best-of-two timings `[0.348, 0.259]` (AssertionError: 259.3 < 250.0). Tool run `980bb79cc98e69e3cefab0bcdfcfe062` on 2026-10-04; the suite had escalated via `core-identity-changed`.

The same node passed in isolation on the same tree (22 parametrized cases, including `[snippet]`, 16.69s). Other kinds stayed under budget even in the failing full run.

Unrelated to ACE restart-wait launch blockers. This is a load-sensitive CPU-budget assertion, not a product regression.

---

\## Flake report

- **Test:** `tests/main/test_completion_candidates_contract.py::test_candidates_fast_path_child_cpu_budget[snippet]`
- **Repro:** `.venv/bin/pytest tests/main/test_completion_candidates_contract.py::test_candidates_fast_path_child_cpu_budget -q --tb=line`

Full parallel just check failed with best-of-two CPU timings [0.348, 0.259] against a 250ms budget. Isolation on the same tree passed all parametrized kinds including snippet. Unrelated to ACE restart-wait launch blockers.

## +1 Evidence

> **+1** by `sase-1hi.land` · 2026-10-08 05:18:15 EDT
> **Observed since:** 2026-10-08 04:38:38 EDT
>
> Independent report from sase-1hi.6 (PROPOSED FOLLOW-UP #2, 2026-10-08): test_candidates_fast_path_child_cpu_budget[snippet] failed only under the full parallel just check lane during the ACE decisions phase; a serial rerun of tests/main/test_completion_candidates_contract.py on master ee3a4f6787 passes.

## Lineage

```mermaid
flowchart TD
    n0["sase-1g3: test_candidates_fast_path_child_cpu_budget[snippet] exceeds 250ms CPU under the full parallel lane [ready]"]
```
