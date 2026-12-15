# Bead: sase-1kf — test\_ace\_page\_restores\_fast\_startup\_overrides\_after\_success sees a leaked \_collect\_artifacts\_project\_choices override in the scoped check lane

[Bead Pages](../README.md) / sase-1kf

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jm.9.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.9.land/README.md) · **Size:** large
**Created:** 2026-10-13 00:13:20 EDT · **Closed:** 2026-10-19 08:11:53 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1a8][1] | Sibling tests/test_ace_testing.py AcePage isolation flake (focus leak) in the same file |
| related | [bead:sase-j7][2] | Active epic fixing process-global state leaking between tests; this flake is a leaked module-attribute override between tests |
| related | file:explicit:2c733ef64a6321897a4a45cf | leak repair origin SHA and closeout |
| related | file:explicit:c1427b09af24705a0b19d2dd | leak repair evidence for the scoped AcePage override |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1a8/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/test_ace_testing.py::test_ace_page_restores_fast_startup_overrides_after_success`
- **Repro:** `just check (scoped serial lane); passes alone: .venv/bin/python -m pytest -q tests/test_ace_testing.py::test_ace_page_restores_fast_startup_overrides_after_success`

Proposed by phase sase-1jm.9.6 (note #1), triaged by the sase-1jm.9 land agent.

Fail/pass observations: `sase tool failures` groups this node (signature d8060e7ed416…) as NEW in 3 scoped `just check` runs by 3 different agents in 3 workspaces between 2026-10-11 16:47 EDT and 2026-10-12 19:07 EDT (latest ToolRun a99f505beba6839e342b3fe9df362063, serial 1-worker scoped lane, 84 min). It passes in isolation at master 1230bb32c1 (`.venv/bin/python -m pytest -q tests/test_ace_testing.py::test_ace_page_restores_fast_startup_overrides_after_success`) and passed in sase-1jm.9.6's focused clean-base rerun. First seen before epic sase-1jm.9 existed, so that epic did not cause it.

Failure (from the a99f505b log): tests/test_ace_testing.py:346 `assert artifacts_actions._collect_artifacts_project_choices is not originals[5]` fails because `originals[5]` is ALREADY `_empty_artifacts_project_choices` (src/sase/ace/testing/_startup.py:238) when the test captures its originals, i.e. an earlier test in the same process left the fast-startup override for `sase.ace.tui.actions.artifacts._collect_artifacts_project_choices` installed (or a monkeypatch captured the patched value and restored it). Order-dependent leak of module-global test state, not a timing flake; the leaking test is not yet identified. Candidates: tests that monkeypatch "sase.ace.tui.actions.artifacts._collect_artifacts_project_choices" while an AcePage fast-startup override is active (tests/ace/tui/test_link_follow_bounded_panes.py:364, test_artifacts_files_filtering.py, test_commits_pane_filters.py, test_artifacts_plans_grouping.py), or an AcePage exit path that skips restoring the override (src/sase/ace/testing/_startup.py:399-406).

## Notes

[2026-10-19T09:46:55Z · 11n--code] Reproduced the ordered leak at 850b9fdfcb in one serial pytest process: test_archived_plan_reveals_through_path_context_after_scan then test_ace_page_restores_fast_startup_overrides_after_success failed at tests/_ace_testing_startup.py:205 because originals[5] was already _empty_artifacts_project_choices. Cause: _open_plans applied function-scoped monkeypatch to _collect_artifacts_project_choices after AcePage entry, so pytest restored the empty helper after page exit. Fix: _install_truncated_archived_plans patches before AcePage (same pattern as _open_stitches / _mounted_pane). Ordered pair plus entry-points caller passed 3/3 serial rounds after the fix; added nested-context and helper lifecycle regressions. No other post-AcePage setters of this function remain outside the new nested-context test.

[2026-10-19T10:29:09Z · 11n--code] Local verification complete at 850b9fdfcb: sase tool run check ca9ded87265fb58ced0376f004252054 TRIAGE pass/exited_zero (~35m). just fix had already reformatted the helper. Landing is deferred while watcher sase-1mk.9.7.2 is --fixed-sha 850b9fdfcb and Full CI 39229885153 is in flight on that SHA, so the test-only leak commit does not reset Master Gate. Close only after the fix is origin-visible and no owner is working it.

[2026-10-19T11:39:26Z · 11n--1] Leak causal fix is in this workspace and locally verified (ToolRun ca9ded87265fb58ced0376f004252054 pass). Cause: function-scoped monkeypatch after AcePage captured _empty_artifacts_project_choices; fix installs truncated archived-plan patches before AcePage and adds test_nested_project_choices_patch_unwinds_before_page_exit. 0.18.0 is tagged/published so HEAD may move; this turn host-finalizes with bead_action keep. Close only after the leak SHA is origin-visible. Public-release proof: file:explicit:c1427b09af24705a0b19d2dd

[2026-10-19T12:11:53Z · 11n--2] Leak repair is origin-visible at e5f2d768eae2eda3a49add0769e5ebb9267055f1 (fix(tests): stop AcePage project-choices leak from nested monkeypatch). Cause was function-scoped monkeypatch after AcePage capturing _empty_artifacts_project_choices; fix installs truncated archived-plan patches before AcePage. Ordered serial pair plus nested-context regression passed; sase tool run check ca9ded87265fb58ced0376f004252054 and follow-up just check 851ef0db010d7fc2750154d90fb67dfa both pass. No active worker owns this task (READY). 0.18.0 is already tagged/published; this test-only fix is post-tag.

## +1 Evidence

> **+1** by `sase-1mk.9.land` · 2026-10-18 23:53:05 EDT
> **Observed since:** 2026-10-18 23:43:46 EDT
>
> Independent recurrence proposed by phase sase-1mk.9.3 (note #1, epic sase-1mk.9) on 2026-10-18 and triaged by the sase-1mk.9 land agent. Scoped 'sase tool run check' ToolRun 26eed4f2318f79530d975401953ef079 finished with 2,022 passed and tests/test_ace_testing.py::test_ace_page_restores_fast_startup_overrides_after_success as its only NEW failure. The phase's link-follow fix (f457166f4a) does not touch the AcePage fast-startup overrides.

## Lineage

```mermaid
flowchart TD
    n0["sase-1kf: test_ace_page_restores_fast_startup_overrides_after_success sees a leaked _collect_artifacts_project_choices override in the scoped check lane [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jm.9.land][1] | Confirm owner bead state for land triage of sase-1jm.9 check failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.9.land/README.md

<!-- sase:referenced-by:end -->
