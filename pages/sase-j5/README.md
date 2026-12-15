# Bead: sase-j5 — flake-baseline gate never clears a renamed or deleted test's node ID

[Bead Pages](../README.md) / sase-j5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-j0.w1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-j0.w1.md) · **Size:** medium
**Created:** 2026-08-10 15:18:01 EDT · **Closed:** 2026-08-10 21:08:20 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-jb][1] | flake-baseline gate never clears a renamed or deleted test's node ID; same gate, different defect (baseline bookkeeping rather than this node's mechanism). |
| related | [bead:sase-nv][2] | the same gate's already-fixed sibling case (renamed/deleted node IDs reported as stale via the collectible-node oracle). Its close left the 'node still collects but has been fixed' case unhandled, which is exactly this bead. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jb/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nv/README.md

<!-- sase:links:end -->

## Description

tools/selection_health --fail-on-new-flake (reproducible_flake_nodeids, tests/_test_selection_health.py:183) flags a node ID as a reproducible flake whenever it fails across two disjoint change sets with no independent interleaved pass. When a flaky test is renamed or deleted, its old node ID can never appear in a passing run again -- there is no test left to run under that ID -- so it stays flagged as a reproducible flake forever, regardless of commit ordering, until someone manually bumps the baseline's effective-after cutoff past every one of its historical failures. This defect was masked by the cutoff bump landed for tests/reproducible_flake_baseline.txt as part of the sase-ct retirement (commit 83bb8a6f7), which incidentally cleared the concrete instance below, but the underlying mechanism gap remains and will silently recur the next time a flaky test is renamed. Concrete instance: tests/test_run_pytest_main.py::test_main_cost_mode_arms_only_the_cost_recorder was renamed to test_main_cost_mode_arms_cost_and_health_recorders by commit 1417de7db; the old node ID had a 14:33Z failure recorded against it and could never pass again under that name. Fix direction: the gate should skip (or report separately as stale, rather than as a live reproducible flake) any recorded node ID that is not present in the currently collected test suite. Lesser context to include, not separate scope: of 201 distinct record heads in the store at authoring time, git_commit_order_oracle failed to resolve exactly 1 (a commit from another workspace not present in that checkout); unresolved heads fall back to sequence order and sort last (_ordered_flake_candidate_runs, tests/_test_selection_health.py:244). At 1 of 201 this was not distorting the verdict, but it is the mechanism by which cross-workspace records could be mis-ordered -- worth a look if this ever becomes a larger fraction.

## Notes

[2026-08-11T01:08:20Z · sase-j7.5] Verified on current tree: 1b47ea712 adds the collectible-node oracle/stale report and unresolved commit-order count; targeted regressions passed with .venv/bin/python -m pytest -q -p no:randomly tests/test_test_selection_health_correlation.py::{test_reproducible_flake_nodeids_omits_a_node_the_oracle_reports_uncollectable,test_stale_flake_nodeids_reports_exactly_what_the_collectible_check_excluded,test_unresolved_commit_order_count_counts_heads_the_oracle_cannot_resolve} tests/test_selection_health_tool.py::test_fail_on_new_flake_treats_an_uncollectable_node_as_stale_not_a_flake (4 passed in 1.51s).

## Lineage

```mermaid
flowchart TD
    n0["sase-j5: flake-baseline gate never clears a renamed or deleted test's node ID [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17m.4.1.land][1] | Check whether stale baseline IDs proposal is already addressed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17m.4.1.land/README.md

<!-- sase:referenced-by:end -->
