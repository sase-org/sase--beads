# Bead: sase-fp.8 — sase-fp landing — a budget guard that measures the set, and a false-negative metric that measures selection

[Bead Pages](../README.md) / [sase-fp](README.md) / sase-fp.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-fp.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.land/README.md) · **Assignee:** `sase-fp.8.land`
**Created:** 2026-08-06 01:41:37 EDT · **Closed:** 2026-08-06 02:40:16 EDT
**Plan:** [202608/test\_selection\_landing.md](https://github.com/sase-org/sase--plans/blob/main/202608/test_selection_landing.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/test_selection_landing.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/test_selection_landing.md

<!-- sase:links:end -->

## Description

The contract-set budget guard sase-fp introduced stops failing on host load and starts measuring what it claims to measure, the false-negative metric that is sase-fp's own exit criterion stops charging one workspace's flakes to another workspace's selection, and sase-fp lands with an honest reading of both.

## Notes

[2026-08-06T06:40:16Z · sase-fp.8.3] All three phases closed: sase-fp.8.1 (budget guard normalized against a calibration probe, commit 3e8600168), sase-fp.8.2 (false-negative correlation restricted to same-workspace/same-change pairs, commit e7917a268), sase-fp.8.3 (land phase: filed follow-ups, closing epic sase-fp). This sub-epic existed solely to fix the two defects blocking sase-fp's own landing; see sase-fp's close note for the full verification, fix, and metric details.

[2026-08-06T11:01:48Z · sase-fp.8.land] LAND RE-VERIFICATION (sase-fp.8.land, post-close audit). sase-fp.8 and all three phases were already closed by sase-fp.8.3; this pass re-verified the epic against HEAD (5458d8392) and finished the two landing steps that were left undone.

VERIFIED AGAINST SOURCE, NOT JUST NOTES
- sase-fp.8.1 (budget, 3e8600168): tests/_test_contract_budget.py exists at HEAD with HAVE_RESOURCE/resource.getrusage(RUSAGE_CHILDREN), PROBE_BASELINE_CPU_SECONDS=0.77, and the mean-of-two-probes normalization; tests/test_contract_manifest.py asserts measurement.normalized <= _BUDGET_SECONDS (30.0) behind skipif(not HAVE_RESOURCE), not a wall clock. tests/test_contract_budget_normalization.py covers the arithmetic including the loaded-run regression case.
- sase-fp.8.2 (correlate, e7917a268): HEALTH_SCHEMA == 2 in tests/_test_selection_health_store.py; find_false_negatives requires workspace == full_workspace and changed <= full_changed on top of ancestry/not-escalated/not-selected; pre-schema records are counted and excluded; the matching rule is in both the module docstring and _MATCHING_RULE_LINES in the report.
- Both PROPOSED FOLLOW-UP notes on the child beads were filed as tasks by sase-fp.8.3: sase-g0 (contract-manifest collect-only cost, from sase-fp.8.1) and sase-g1 (xdist worker-crash node IDs in full-run records, from sase-fp.8.2). No unfiled proposals remained, so no new /sase_new_task calls were needed in this pass.
- 43 tests across the epic's five affected modules pass at HEAD.

INTEGRATION WITH POST-EPIC COMMITS (3e8600168..HEAD)
- Four refactor commits (00da3981f, b9bb75f8d, 5458d8392, d118883ad) split the epic's own modules. Verified they carried the epic's semantics forward intact: tools/run_pytest, tools/select_tests, and tools/selection_health import from the new _test_selection_changes / _manifest / _report / _health_store / _health_records modules; no contract-manifest change was needed because none of the split modules is contract-marked; the manifest sync guard passes.
- DEFECT FOUND AND FIXED: the docs refresh (531138373, a7e6f0514) landed after e7917a268 but documented the PRE-fix false-negative semantics. docs/development.md defined a false negative by ancestry alone, and justified the shared cross-workspace store as 'the point, since a land agent in one workspace needs to see what phase agents in the others skipped' -- exactly the cross-workspace correlation sase-fp.8.2 removed. Corrected the Selection Health section to state the implemented three-part rule (same workspace, HEAD ancestry, full-run change set covers the scoped run's), why ancestry alone is insufficient (sibling workspaces share master HEAD, so is_ancestor(head, head) is trivially true), and the pre-schema-2 exclusion so a 0 reads as zero-of-a-known-sample. Left in the working tree for the commit finalizer.

CURRENT METRIC (just selection-health at HEAD): false negatives 0; 19 scoped runs (6 escalated, 31.6%), 39 full-lane runs; 33 records predate schema 2 and are excluded. Consistent with the epic's honest reading -- the exit criterion (0 across 30+ varied changes) is still not met and the sample grows with normal use.

LANDING STEPS COMPLETED HERE
- just symvision: green (via just check's lint-symvision gate); no stale sase-fp.8 epic-symbol whitelist entries and no unused code reported.
- plans:202608/test_selection_landing.md: frontmatter now carries status: done (sase-fp.8.3 marked the grandparent plan test_suite_tier1.md done but not this epic's own plan). Revalidated: valid epic plan, 0 warnings.
- just check green end to end: all eleven lint/validation gates plus the scoped test lane.
No bead close was performed: sase-fp.8 was already closed 2026-08-06T06:40:16Z with resolution done.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-fp.8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.8.land/README.md) | [sase-fp.8](sase-fp.8.md) | 0 |
