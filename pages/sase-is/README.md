# Bead: sase-is — Refresh stale contract manifest and re-curate its entry budget

[Bead Pages](../README.md) / sase-is

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.x0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.x0.md) · **Size:** medium
**Created:** 2026-08-10 10:07:40 EDT · **Closed:** 2026-08-10 10:30:21 EDT

## Previously Closed

> ↺ Closed 2026-08-10T14:21:49Z · superseded
>
> Upstream origin/master fixed the contract-manifest red gate before this local task was worked.
>
> Reopened 2026-08-10T14:28:02Z by a +1 from @x2

## Description

Discovered while verifying task-launch prompt changes on 2026-08-10 at origin/master 9fddbbe77 plus only the local bd/work_task/#commit prompt/doc diff. 'just check' escalated to the full non-visual suite and failed tests/test_contract_manifest.py::{test_contract_manifest_matches_marker_selection,test_contract_set_manifest_entry_budget_has_no_hidden_headroom}. Focused prompt-change suites passed, so this is unrelated to the task-launch prompt change. Reproduction: run 'just test tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection tests/test_contract_manifest.py::test_contract_set_manifest_entry_budget_has_no_hidden_headroom'. Failure evidence: marker selection now includes tests/test_probe_core_floor_tool.py that is missing from tests/contract_manifest.txt, and the checked-in manifest contains 38 entries while _MANIFEST_ENTRY_BUDGET remains 36; pytest reports entries over budget ['tests/test_validate_test_environment_tool.py', 'tests/test_xprompt_workflow_schema.py']. Scope: refresh the stale manifest and intentionally re-curate the contract set or update the budget/measured-cost comment per plans/202608/test_suite_tier1.md so the contract-manifest guard is green and meaningful.

## Notes

[2026-08-10T14:10:22Z · bryanbugyi34@gmail.com] Snoozed until 2026-08-13T10:10:22-04:00 (in 3d). Also wakes at 1 more +1. Reason: Deferred from triage.

[2026-08-10T14:14:39Z · wz] Reopened by +1 threshold: reached 1 +1s while snoozed until 2026-08-13T10:10:22-04:00.

[2026-08-10T14:21:49Z · x0] After rebasing onto origin/master 90912ad7d, the focused rerun passed tests/test_contract_manifest.py::{test_contract_manifest_matches_marker_selection,test_contract_set_manifest_entry_budget_has_no_hidden_headroom}; this task's reported failure was superseded by upstream commits that touched tests/contract_manifest.txt and tests/test_contract_manifest.py.

[2026-08-10T14:30:21Z · sase-is] Verified just refresh-contract-manifest regenerated 39 contract manifest entries with no git diff; focused reproduction passed: just test tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection tests/test_contract_manifest.py::test_contract_set_manifest_entry_budget_has_no_hidden_headroom (2 passed).

## +1 Evidence

> **+1** by `wz` · 2026-08-10 10:14:39 EDT
>
> Independent recurrence while verifying bead list size rendering on 2026-08-10: the escalated full non-visual lane from just test-scoped failed tests/test_contract_manifest.py::{test_contract_manifest_matches_marker_selection,test_contract_set_manifest_entry_budget_has_no_hidden_headroom}. The failure matches this bead exactly: marker selection includes tests/test_probe_core_floor_tool.py missing from tests/contract_manifest.txt, and the manifest still has 38 entries against _MANIFEST_ENTRY_BUDGET=36. This patch touches bead CLI presentation, not the contract manifest.

> **+1** by `x2` · 2026-08-10 10:28:02 EDT
>
> Independent reproduction while verifying runner-slot queue display ordering on 2026-08-10. Required just check escalated to the full non-visual suite and failed tests/test_contract_manifest.py::{test_contract_manifest_matches_marker_selection,test_contract_set_manifest_entry_budget_has_no_hidden_headroom}. Serial rerun reproduced both failures: marker selection includes tests/test_probe_core_floor_tool.py missing from tests/contract_manifest.txt, and the committed manifest remains 38 entries while _MANIFEST_ENTRY_BUDGET is 36. This patch does not touch the contract manifest or test-selection contract set.

## Lineage

```mermaid
flowchart TD
    n0["sase-is: Refresh stale contract manifest and re-curate its entry budget [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-is](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-is/README.md) | [sase-is](README.md) | 0 |
