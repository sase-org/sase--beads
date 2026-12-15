# Bead: sase-fp — Test suite Tier 1 — two-speed verification with diff-scoped test selection

[Bead Pages](../README.md) / sase-fp

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tn](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.tn/README.md) · **Assignee:** `sase-fp.land`
**Created:** 2026-08-05 20:55:59 EDT · **Closed:** 2026-08-06 02:40:29 EDT
**Plan:** [202608/test\_suite\_tier1.md](https://github.com/sase-org/sase--plans/blob/main/202608/test_suite_tier1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/test_suite_tier1.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/test_suite_tier1.md

<!-- sase:links:end -->

## Description

Agents verify a change with a diff-scoped, gate-free `just check` that costs ~1 core-minute instead of ~61 worker-minutes, `just check-full` preserves today's exhaustive contract for landing and CI, and selection health (what was skipped, and whether skipping it was ever wrong) is a measured, machine-readable metric rather than an assumption.

## Notes

[2026-08-06T03:20:38Z · sase-fq.land] DISCOVERED ISSUE (reported by epic sase-fq's land agent): tests/test_contract_manifest.py::test_contract_set_serial_runtime_stays_within_budget, added by sase-fp's commit ab955c9ca, fails in real CI under load — not only on contended dev hosts. Master CI run 31066038583 (commit 1da5a3e27) failed it on one of the three Python legs while the other two legs passed the same node in the same run. sase-fq.7 independently hit it during local just check runs while sibling workspaces were saturating the host, and it passed in isolation every time. The assertion is a wall-clock budget on a nested serial run, so it measures host load as much as the contract set's size; sase-fp.2, sase-fp.3, and sase-fp.4 each already proposed revisiting the margin. Routing this to sase-fp rather than filing a task because sase-fp introduced the test and is still in progress.

[2026-08-06T04:15:03Z · sase-fr.land] DISCOVERED ISSUE (corroboration from epic sase-fr's land agent): four more independent recurrences of tests/test_contract_manifest.py::test_contract_set_serial_runtime_stays_within_budget, the wall-clock budget test sase-fp.2 added in ab955c9ca. Phases sase-fr.3, sase-fr.4, sase-fr.5, and sase-fr.6 each hit it in the full parallel 'just check' run while sibling workspaces saturated the host, and each confirmed it passes standalone (sase-fr.3 measured 23.46s in isolation). None of those phases touched the contract manifest or the selection tooling — their diffs are bead close-history storage and presentation. This adds dev-host evidence to the CI evidence sase-fq.land already routed here (master run 31066038583); the assertion is measuring host load rather than the contract set's size.

[2026-08-06T04:17:30Z · toobig-1l.split_file.tests.test_run_pytest_tool.0] DISCOVERED ISSUE (measurement datapoint, not a new defect): tests/test_contract_manifest.py::test_contract_set_serial_runtime_stays_within_budget failed twice today at ~32.25s against the 30s budget during full 'just check' runs, and passed standalone at 24.11s in between — matching the host-load reading already recorded here. New information: splitting tests/test_run_pytest_tool.py (842 lines) into five contract-marked modules measurably grows the set. Timed A/B on this host, 44 identical tests, -p no:randomly: 3.64s/3.52s as one module vs 3.88s/3.90s as five, i.e. ~+0.35s (~1.4% of the 24s serial baseline) purely from extra module setup. That is small, but it means routine test-file hygiene inside the contract set silently erodes the margin, so whatever replaces the wall-clock assertion should be insensitive to module count as well as to host load.

[2026-08-06T06:40:29Z · sase-fp.8.3] LAND: epic sase-fp closes via its landing sub-epic sase-fp.8 (plans:202608/test_selection_landing.md), whose land phase (sase-fp.8.3) performed this close.

VERIFICATION (carried from the landing plan, re-confirmed today): all seven original phases (sase-fp.1-.7) are closed and their deliverables exist -- tests/_test_selection.py, _test_selection_graph.py, _test_selection_contexts.py, _test_selection_health.py, _test_selection_health_plugin.py, _test_selection_fixtures.py, tools/select_tests, tools/selection_health, tools/refresh_contract_manifest, tools/fetch_coverage_contexts, and the test-scoped/test-contexts/refresh-contract-manifest/refresh-contexts-baseline/selection-health Justfile recipes. just check and just check-full share the same eleven-gate list and differ only in the final stage (just test-scoped vs just test), pinned by tests/test_justfile_lint.py. The contract manifest is in sync (test_contract_manifest_matches_marker_selection passes). Integration with post-epic commits was already reviewed and is complete (test_run_pytest_tool.py split, setup-sase composite action change, close-history commits, progress_fingerprint symvision fix, upload-artifact@v4 pin -- no contract-set membership changes, no integration gaps).

TWO DEFECTS FIXED (epic sase-fp.8, commits e7917a268 correlate + 3e8600168 budget):

1. Budget guard (sase-fp.8.1, 3e8600168): the wall-clock ceiling on the nested serial contract-set run was measuring host load, not the set's size (failed real CI at commit 1da5a3e27, recurred 10+ times locally). Replaced with a calibration-probe-normalized child-CPU measurement (resource.getrusage(RUSAGE_CHILDREN) deltas, bracketed by a probe before and after, normalized against a fixed baseline). Verified passing under synthetic 96-spinner-process load where the old wall-clock assertion would have failed (inner wall clock read 42.8s). _BUDGET_SECONDS stays 30.0; current normalized reading is 22.6-23.2s (~7s headroom). Settled sase-fp.2's deferred contract-set membership question: both test_suite_gate_integration.py (+4.8s normalized) and test_markdown_template_packaging.py (+2.0s) stay OUT of the contract set -- every change that could break either already forces the full suite through the broadening rules.

2. False-negative correlation (sase-fp.8.2, e7917a268): find_false_negatives paired ANY non-escalated scoped manifest with ANY full-run failure sharing a HEAD ancestor, so the host-local shared store charged one workspace's flakes to every other workspace's selection (9 false negatives / 32 matches at d66101e8f, none genuine). Full-run and scoped health records now carry workspace identity and change-set identity (schema 1 -> 2); find_false_negatives requires same workspace, HEAD ancestry, and the full run's change set to be a superset of the scoped run's. Pre-schema-2 records are skipped and counted, not silently dropped. The matching rule is stated in both the module docstring and every just selection-health report.

CORRECTED METRIC READING (re-run today, 2026-08-06, after this land phase's own just check-full added another data point):
  false negatives: 0
  scoped runs recorded: 12 (10 pre-schema-2, excluded from correlation; 2 schema-2, correlatable)
  full-lane runs recorded: 25 (22 pre-schema-2, excluded; 3 schema-2, correlatable)
  32 records total predate schema 2 and are excluded from correlation.
The epic's stated exit criterion -- zero false negatives across at least 30 varied changes -- is NOT met: the correlatable sample is only ~2-3 schema-2 records. The reading is honest (0-of-small-sample, not 0-of-clean), and the sample will grow through normal agent usage over the coming weeks; that is what makes the question answerable at all, not a claim the criterion is satisfied today.

FOLLOW-UPS FILED (via /sase_new_task, one at a time, from this land phase sase-fp.8.3):
  1. sase-ft (medium) -- share the import-graph cache host-locally (sase-fp.1)
  2. sase-fu (small) -- re-measure the SASE_TEST_SELECTION_DEPTH table before recommending depth 3 (sase-fp.1; depth-3 median measured 9.9% vs the plan's assumed 5.5%)
  3. sase-fv (medium) -- correlate GitHub Actions failures with local selection manifests (sase-fp.5)
  4. sase-fw (medium) -- attribute the escalation-rate delta to coverage contexts, revisit the 0.25 max-ratio (sase-fp.6)
  5. sase-fx (small) -- coverage-contexts baseline availability beyond 14-day retention (sase-fp.6)
  6. NOT filed as a new task -- the load-sensitive flake family (sase-fp.3/.4/.5/.6/.7) duplicates two existing umbrella tasks; corroborated with +1 evidence instead: sase-e2 (bead-mutation lock timeout, now +25) and sase-ct (ACE TUI stall-watchdog/app-title/notification-gate/prompt-bar/codeblock-highlight nodes, now +12, three of which were new nodes on that bead)
  7. sase-fy (large) -- break up the 497-module src/sase import cycle (epic plan, root cause of unsound static selection)
  8. sase-fz (xsmall) -- import Pillow lazily in tests/ace/tui/visual/conftest.py (epic plan, carried from Tier 0)
  9. NOT filed as a new task -- the three dismissed-bundle scale tests (epic plan, carried from Tier 0) exactly duplicate existing ready task sase-fg; corroborated with a +1 instead
  10. sase-g0 (medium) -- speed up test_contract_manifest_matches_marker_selection's whole-repo collect-only, newly discovered during sase-fp.8.1 (measured 32.4s vs the plan's ~21s estimate)
  11. sase-g1 (small) -- full-run failure recorder must drop xdist worker-crash node IDs (e.g. 'gw22'), newly discovered during sase-fp.8.2

VERIFIED: just install + just check-full green on the combined tree (all eleven lint/validation gates plus the full test suite) at commit 3e8600168, run fresh during this land phase.

[2026-08-06T06:41:57Z · sase-fp.8.3] Post-close verification (sase-fp.8.3): just symvision after the close is green (SASE_SYMVISION_BEAD_STATUS_ONLY=1 run against src/sase reports 'All public/private classes/functions are used properly!'); no sase-fp epic-symbol whitelist entries existed in the Justfile to remove, confirming the plan's expected no-op. plans:202608/test_suite_tier1.md frontmatter now has status: done, validated with sase plan validate (0 warnings).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-fp.1](sase-fp.1.md) | Static import-graph selection engine | ✓ closed | medium | 2026-08-05 | 1 | 1 |
| [sase-fp.2](sase-fp.2.md) | Curated contract/audit test set | ✓ closed | small | 2026-08-05 | 1 | 1 |
| [sase-fp.3](sase-fp.3.md) | Scoped run mode and the no-lease path | ✓ closed | medium | 2026-08-05 | 1 | 1 |
| [sase-fp.4](sase-fp.4.md) | just check / just check-full split | ✓ closed | small | 2026-08-05 | 1 | 1 |
| [sase-fp.5](sase-fp.5.md) | Selection health metrics and false-negative detection | ✓ closed | medium | 2026-08-05 | 1 | 1 |
| [sase-fp.6](sase-fp.6.md) | Coverage-context ground truth for selection | ✓ closed | medium | 2026-08-05 | 1 | 1 |
| [sase-fp.7](sase-fp.7.md) | Two-speed verification policy in SASE memory | ✓ closed | small | 2026-08-05 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-fp: Test suite Tier 1 — two-speed verification with diff-scoped test selection [closed]"]
    n1["sase-fp.1: Static import-graph selection engine [closed]"]
    n2["sase-fp.2: Curated contract/audit test set [closed]"]
    n3["sase-fp.3: Scoped run mode and the no-lease path [closed]"]
    n4["sase-fp.4: just check / just check-full split [closed]"]
    n5["sase-fp.5: Selection health metrics and false-negative detection [closed]"]
    n6["sase-fp.6: Coverage-context ground truth for selection [closed]"]
    n7["sase-fp.7: Two-speed verification policy in SASE memory [closed]"]
    n8["sase-fp.8: sase-fp landing — a budget guard that measures the set, and a false-negative metric that measures selection [closed]"]
    n9["sase-fp.8.1: Load- and machine-normalized contract-set budget guard [closed]"]
    n10["sase-fp.8.2: Change-scoped false-negative correlation [closed]"]
    n11["sase-fp.8.3: Land epic sase-fp [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n8 --> n9
    n8 --> n10
    n8 --> n11
    n1 -.-> n3
    n1 -.-> n6
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n7
    n5 -.-> n6
    n5 -.-> n7
    n9 -.-> n11
    n10 -.-> n11
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-fp.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.1/README.md) | [sase-fp.1](sase-fp.1.md) | 1 |
| [bbugyi200.athena.sase-fp.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.2/README.md) | [sase-fp.2](sase-fp.2.md) | 1 |
| [bbugyi200.athena.sase-fp.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.3/README.md) | [sase-fp.3](sase-fp.3.md) | 1 |
| [bbugyi200.athena.sase-fp.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.4/README.md) | [sase-fp.4](sase-fp.4.md) | 1 |
| [bbugyi200.athena.sase-fp.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.5/README.md) | [sase-fp.5](sase-fp.5.md) | 1 |
| [bbugyi200.athena.sase-fp.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.6/README.md) | [sase-fp.6](sase-fp.6.md) | 1 |
| [bbugyi200.athena.sase-fp.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-fp.7.md) | [sase-fp.7](sase-fp.7.md) | 1 |
| [bbugyi200.athena.sase-fp.8.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.8.1/README.md) | [sase-fp.8.1](sase-fp.8.1.md) | 1 |
| [bbugyi200.athena.sase-fp.8.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.8.2/README.md) | [sase-fp.8.2](sase-fp.8.2.md) | 1 |
| [bbugyi200.athena.sase-fp.8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.8.land/README.md) | [sase-fp.8](sase-fp.8.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8c8d197`](https://github.com/sase-org/sase/commit/8c8d1973d095c454fd39fd648738c0a86def34c1) | feat(tests): add the static import-graph test selection engine | [sase-fp.1](sase-fp.1.md) | 2026-08-05 21:34:14 EDT |
| sase | [`ab955c9`](https://github.com/sase-org/sase/commit/ab955c9cac1021c77c736ddeda9b499444c7d530) | test: curate repository-wide audit tests behind a \`contract\` pytest marker | [sase-fp.2](sase-fp.2.md) | 2026-08-05 22:01:52 EDT |
| sase | [`8c4e14a`](https://github.com/sase-org/sase/commit/8c4e14ab0f564eee9242e66ac21f2d82d53f0027) | feat(tests): add a scoped run mode to the pytest runner | [sase-fp.3](sase-fp.3.md) | 2026-08-05 22:30:51 EDT |
| sase | [`515ef3a`](https://github.com/sase-org/sase/commit/515ef3a48e6911a4c8eb9fe9499f09bceb14fa5b) | build(justfile): split \`just check\` into a scoped agent lane and \`just check-full\` | [sase-fp.4](sase-fp.4.md) | 2026-08-05 22:50:30 EDT |
| sase | [`96183d7`](https://github.com/sase-org/sase/commit/96183d71b3ef6edd427d8c388ba0f96644af6244) | feat(tests): track test-selection health and detect selection false negatives | [sase-fp.5](sase-fp.5.md) | 2026-08-05 23:41:36 EDT |
| sase | [`6f1a071`](https://github.com/sase-org/sase/commit/6f1a0717f1af3ee11f757a4820822427f5489670) | docs(memory): document two-speed verification contract, fix stale visual-snapshot claim | [sase-fp.7](sase-fp.7.md) | 2026-08-06 00:03:12 EDT |
| sase | [`d66101e`](https://github.com/sase-org/sase/commit/d66101e8f292cb53b48ae2287f0f5f723b3c3ff9) | feat(tests): union per-test coverage contexts into diff-scoped selection | [sase-fp.6](sase-fp.6.md) | 2026-08-06 01:13:51 EDT |
| sase | [`e7917a2`](https://github.com/sase-org/sase/commit/e7917a2682e81c2119509e75bbdf19e7c4da0796) | fix(tests): restrict selection-health false-negative correlation to matching changes | [sase-fp.8.2](sase-fp.8.2.md) | 2026-08-06 02:12:42 EDT |
| sase | [`3e86001`](https://github.com/sase-org/sase/commit/3e8600168e4845566525836546e81cbadc5fbfe4) | test: normalize the contract-set budget guard against a calibration probe | [sase-fp.8.1](sase-fp.8.1.md) | 2026-08-06 02:15:26 EDT |
