# Bead: sase-10w — Green CI, a fed selector, and the v0.17.2 release

[Bead Pages](../README.md) / sase-10w

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0kh](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0kh.md) · **Assignee:** `sase-10w.land`
**Created:** 2026-09-14 09:06:44 EDT
**Plan:** [202609/green\_ci\_fast\_lane\_v0\_17\_2.md](https://github.com/sase-org/sase--plans/blob/main/202609/green_ci_fast_lane_v0_17_2.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/green_ci_fast_lane_v0_17_2.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/green_ci_fast_lane_v0_17_2.md

<!-- sase:links:end -->

## Description

Master Gate and Full CI pass on the master tip, the diff-scoped test lane stops escalating on stale coverage baselines so `just check` gets fast again, and sase v0.17.2 reaches PyPI through the ci_watch-owned release path.

## Notes

[2026-09-14T15:28:25Z · 0kk--code] DISCOVERED ISSUE from sase-10r implementation verification (2026-09-14): current main checkout still has unrelated verification gates red outside the apollo disk-reclaim diff. Core repo `just check` failed in clippy before tests with `crates/sase_core/src/procs/runtime.rs:189 evaluate_candidate` hitting `clippy::too_many_arguments` (8/7); this turn did not touch that file, and focused Rust managed_tmp tests passed (17 passed). Main repo `just check` passed fmt, ruff, mypy, feature flags, pyscripts, test-waits, changelog, and patch/stitch terminology, then failed only lint(symvision) on unused public `continuation_protected_dirs` in `src/sase/core/continuation_retention.py` and `iter_ace_run_month_dirs` in `src/sase/core/agent_artifact_shards.py`; this turn did not touch those files. Focused Python tests for the apollo work passed (106 passed). Routing here because this epic owns green CI / red-lane acceptance on current master; no standalone task bead created.

[2026-09-14T19:42:36Z · 0ky--1] DISCOVERED ISSUE: Required just check for the metadata pager fix at HEAD 2e0dd5ee46fe4b8ef583e2c6a2c901c3652a8685 failed only tests/sdd/test_git_identity_fixture.py::test_sdd_git_identity_survives_empty_home_subprocess (1 failed, 41691 passed, 15 skipped; 10 workers, 671.87s). The nested pytest completed its target successfully, but inherited SASE_PYTEST_TMP_REDIRECTED/TMPDIR and its leak guard saw another worker's transient sase-usage-probe-e_kax25m under the shared outer-run temp root. Exact node rerun on unchanged tree passed (1 passed in 6.77s). This new phase sase-10w.2 subprocess fixture preserves the outer suite scratch environment without isolating the nested guard, so parent-worker activity can fail it. Evidence: file:monitor-retained-log:k7zjjhbracj7 and file:monitor-stage:test-scoped-3646246-1789414613741834082-8949acab. Route to active epic because it owns the new hermetic git-identity fixture; no duplicate task created.

[2026-09-14T20:15:14Z · 0ky--2] DISCOVERED ISSUE: Exhaustive verification of the unrelated metadata pager fix at HEAD 2e0dd5ee46fe4b8ef583e2c6a2c901c3652a8685 (2026-09-14, monitor k7ahvd2rnzx6) passed all lint/SASE/committed-plan gates and 41692 pytest tests with 15 skipped, but just check-full exited 1 at test-cost because the global leak detector reported 28 environment changes. All 28 are the same six keys: GIT_AUTHOR_NAME, GIT_AUTHOR_EMAIL, GIT_COMMITTER_NAME, GIT_COMMITTER_EMAIL, GIT_CONFIG_GLOBAL, and GIT_CONFIG_SYSTEM. Each of 14 workers records the keys being added on its first test and removed on its final test. tests/conftest.py::_configure_test_git_identity (session autouse fixture introduced by cc91c0aa4, phase sase-10w.2) sets and undoes those keys inside tests/_global_state_leak_detector.py::GlobalStateLeakDetector.pytest_runtest_protocol before/after snapshots, so session fixture setup/teardown is misclassified as test poisoning. No pager test is named in the report. Evidence snapshot: file:explicit:2c28aed52e0cc1855ce69c82; full command evidence: file:monitor-retained-log:k7ahvd2rnzx6. The earlier nested TMPDIR fixture failure recorded in note #2 passed in this full run. Route this separate fixture/detector integration blocker to the owning active epic; no new task and no unrelated source changes.

[2026-09-15T18:56:41Z · 0lg--code] DISCOVERED ISSUE: Required just check for claude_provider_background_wait_guard implementation (2026-09-15, workspace sase_25) passed fmt (python), fmt (markdown), lint keep-sorted, ruff, mypy, feature flags, pyscripts, test waits, changelog, patch/stitch terminology, symvision, and toobig, then failed only SASE validation at init memory --check. The validation reported that 6 generated memory/provider-shim files are stale and need `sase init memory`: `sase/memory/README.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `QWEN.md`, and `OPENCODE.md`. This turn is not authorized to edit memory/generated shims (the approved plan touches only Claude provider code/tests), so no standalone memory task was created; routing here because this epic owns current green-CI/red-lane acceptance.

[2026-09-15T19:14:23Z · sase-117.5.land] DISCOVERED ISSUE: Required just check for settlement_handoff_recovery implementation (2026-09-15, workspace sase_15) passed fmt, ruff, mypy, feature flags, pyscripts, test waits, changelog, patch/stitch terminology, symvision, and toobig, then failed only SASE validation at init memory --check. The validation reported that generated memory output would update sase/memory/README.md (+1 -1). This turn is not authorized to edit memory/generated shims because the approved settlement handoff plan does not name a memory change. Focused settlement handoff/reconciliation/TUI tests and the requested TUI perf guardrails passed. Routing here because this epic owns current green-CI/red-lane acceptance; no standalone memory task created.

[2026-09-17T12:22:14Z · sase-11e.8.6.5.4.land] DISCOVERED ISSUE: Landing sase-11e.8.6.5.4 collected phase sase-11e.8.6.5.4.4 note #2, which independently observed tests/sdd/test_git_identity_fixture.py::test_sdd_git_identity_survives_empty_home_subprocess fail under full just check and pass unchanged in isolation on 2026-09-16. Corroborated node-specific flake task sase-120 (+2). This is also causally related to the test-owned git-identity fixture introduced by phase sase-10w.2 and the nested temporary-root interference described in this epic note #2. No new reproduction or separate duplicate task is claimed.

[2026-09-25T14:42:23Z · sase-18z.land] DISCOVERED ISSUE: Phase sase-18z.2 proposed follow-up about a guarded just check staying CPU-active in scoped pytest for 50 minutes. Independent landing reproduction on master 1523580bc6, ToolRun 41813cad77e2ae9d5ffba6fdc1a8730e: all formatting/lint/SASE/committed-plan stages passed, then four-worker test (scoped) remained CPU-active for 30m35s with no terminal result; stopped to free the shared host before proposing remaining sase-18z layout work. The phase also reported a separate session-header assertion that current commit 24615e18d4 fixed; its exact test now passes. This slow scoped lane belongs to sase-10w.5 fresh-baseline/selector acceptance, whose goal is to keep just check fast; please compare this ToolRun selection and timing against the refreshed contexts baseline. No standalone task created.

[2026-09-26T08:35:40Z · sase-19f.land] DISCOVERED ISSUE from sase-19f.1 note #1 and sase-19f.2 note #1: core clean-base Clippy -D warnings has deterministic nonminimal_bool in agent_runtime.rs, agent_scan/index/maintenance.rs, fleet_owner_facts.rs, tool_run/store/triage.rs and manual_range_contains in provider_usage/mod.rs. These files were untouched by sase-19f and the expressions remain on current sase-core HEAD 6953a96. Routing here because this epic owns green CI; the earlier core Clippy issue in this epic note #1 was a different warning and location. No separate task created.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-10w.1](sase-10w.1.md) | Fix the deterministic red-lane test failures at master tip | ✓ closed | medium | 2026-09-14 | 1 | 1 |
| [sase-10w.2](sase-10w.2.md) | Test-owned git identity for every test-created repository | ✓ closed | medium | 2026-09-14 | 1 | 1 |
| [sase-10w.3](sase-10w.3.md) | Rebaseline the drifted ACE PNG goldens | ✓ closed | medium | 2026-09-14 | 1 | 1 |
| [sase-10w.4](sase-10w.4.md) | Re-derive the scoped lane's serial-budget crossover from current evidence | ✓ closed | small | 2026-09-14 | 1 | 1 |
| [sase-10w.5](sase-10w.5.md) | Observe green CI and feed the selector a fresh baseline | ◐ in_progress | medium | 2026-09-14 | 1 | 1 |
| [sase-10w.6](sase-10w.6.md) | Ship sase v0.17.2 to PyPI through ci\_watch | ◐ in_progress | small | 2026-09-14 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-10w: Green CI, a fed selector, and the v0.17.2 release [in_progress]"]
    n1["sase-10w.1: Fix the deterministic red-lane test failures at master tip [closed]"]
    n2["sase-10w.2: Test-owned git identity for every test-created repository [closed]"]
    n3["sase-10w.3: Rebaseline the drifted ACE PNG goldens [closed]"]
    n4["sase-10w.4: Re-derive the scoped lane's serial-budget crossover from current evidence [closed]"]
    n5["sase-10w.5: Observe green CI and feed the selector a fresh baseline [in_progress]"]
    n6["sase-10w.6: Ship sase v0.17.2 to PyPI through ci_watch [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n3
    n1 -.-> n5
    n2 -.-> n5
    n3 -.-> n5
    n4 -.-> n5
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-10w.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-10w.1/README.md) | [sase-10w.1](sase-10w.1.md) | 1 |
| [bbugyi200.athena.sase-10w.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-10w.2/README.md) | [sase-10w.2](sase-10w.2.md) | 1 |
| [bbugyi200.athena.sase-10w.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-10w.3/README.md) | [sase-10w.3](sase-10w.3.md) | 1 |
| [bbugyi200.athena.sase-10w.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-10w.4/README.md) | [sase-10w.4](sase-10w.4.md) | 1 |
| [bbugyi200.athena.sase-10w.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-10w.5/README.md) | [sase-10w.5](sase-10w.5.md) | 1 |
| [bbugyi200.athena.sase-10w.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-10w.6/README.md) | [sase-10w.6](sase-10w.6.md) | 0 |
| [bbugyi200.athena.sase-10w.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-10w.land/README.md) | [sase-10w](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`5024571`](https://github.com/sase-org/sase/commit/5024571a3254393d56c2c9d5cf45fac996d18128) | fix(monitor): repair store\_lane and monitor \_\_init\_\_ imports | [sase-10w.1](sase-10w.1.md) | 2026-09-14 09:28:11 EDT |
| sase | [`526df13`](https://github.com/sase-org/sase/commit/526df13e48b81e8128b37552e76233e362d75775) | fix(scope): recalibrate scoped lane budget | [sase-10w.4](sase-10w.4.md) | 2026-09-14 10:14:34 EDT |
| sase | [`d0a849d`](https://github.com/sase-org/sase/commit/d0a849df74be36f030ec392f30e159b54a65cb36) | test(ace): rebaseline drifted ACE PNG goldens and fix shell-label squeeze truncation | [sase-10w.3](sase-10w.3.md) | 2026-09-14 11:15:49 EDT |
| sase | [`cc91c0a`](https://github.com/sase-org/sase/commit/cc91c0aa435c225402a4598dc6adf998ef257510) | test: make git identity hermetic in tests | [sase-10w.2](sase-10w.2.md) | 2026-09-14 11:18:09 EDT |
| sase | [`9ff2662`](https://github.com/sase-org/sase/commit/9ff2662c0cb7ea116faa07d58515e26985c52e15) | fix(ci): bump pinned sase-core revision | [sase-10w.5](sase-10w.5.md) | 2026-09-14 11:42:24 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-19f.6.4.land][1] | Confirm parent follow-up clean-base Clippy owner | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-19f.6.4.land/README.md

<!-- sase:referenced-by:end -->
