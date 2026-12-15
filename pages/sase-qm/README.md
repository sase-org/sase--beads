# Bead: sase-qm — test\_commits\_pilot\_drives\_live\_filter\_bar\_detail\_copy\_and\_toggles fails under the full parallel lane, passes on rerun

[Bead Pages](../README.md) / sase-qm

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.074](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.074/README.md) · **Size:** large
**Created:** 2026-08-18 19:46:48 EDT · **Closed:** 2026-08-24 13:29:24 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | the retired umbrella for 'ACE TUI test fails under the full parallel run, passes in isolation'. DO NOT +1 or reopen it; its close reason mandates exactly this route (a narrow node-specific bead plus a RELATED note). This bead exists beca... |
| related | [bead:sase-ni][2] | 'Stabilize Vim normal-key containment tests under the full parallel lane'. The 45 errors in this bead's run 1 were all tests/ace/tui/widgets/test_vim_normal_key_containment.py and belong to that bead, not this one; all 45 passed on rerun... |
| related | [bead:sase-oz][3] | the other node that failed in the same two 'just check' runs (test_ace_page_fast_startup_is_structurally_quiet, AcePage teardown race). Same runs, same lane, different mechanism: sase-oz is about background work outliving AcePage.__aexit... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ni/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-oz/README.md

<!-- sase:links:end -->

## Description

`tests/ace/tui/test_commits_pane_interactions.py::test_commits_pilot_drives_live_filter_bar_detail_copy_and_toggles`
fails under the full parallel lane and passes on rerun on the same tree. This is
another node in the `sase-ct` "ACE TUI test fails under the full parallel run,
passes in isolation" class, filed node-specific per that retired umbrella's
close policy.

OBSERVED on master ec048b168 plus a local `tests/_suite_gate.py` module split
(the sase-q7 toobig fix — test-support only, zero `src/sase` changes and zero
ACE/TUI files touched). Because `tests/_suite_gate.py` is a
`ROOT_CONFTEST_PATHS` broadening path, both `just check` runs escalated to the
full suite:

- run 1: `2 failed, 33801 passed, 13 skipped, 45 errors in 529.94s`
- run 2: `2 failed, 33801 passed, 13 skipped in 550.51s`

This node was one of the two failures in run 2 (the other is
`test_ace_page_fast_startup_is_structurally_quiet`, corroborated on `sase-oz`).
The 45 errors in run 1 were all
`tests/ace/tui/widgets/test_vim_normal_key_containment.py`, already owned by
`sase-ni`, and all 45 passed on rerun.

NOT REPRODUCED serially: rerunning this node together with
`test_ace_page_fast_startup_is_structurally_quiet` on the identical tree with
`-p no:randomly` passed in 8.11s (3.89s for this node). So it is parallel-lane
only, same shape as the rest of the class.

FAILURE POINT: the failure lands inside the `async with AcePage(initial_tab="patches")`
body, after `page.press("1")` and `expect_state("artifacts_subtab", "stitches")`,
in the `page.wait_for(...)` chain that waits for `pane.result is result` and then
for `bool(diff_calls)` before reading `#stitches-detail`. Ran on `gw2`. The full
traceback tail was not captured before the log rotated; whoever picks this up
should re-run under `just test-contention` to get a clean capture. Note the test
monkeypatches `commits_module.run_vcs_log` and `commits_module.load_commit_diff_text`
and records the collector's thread id, so a plausible reading is that one of the
two `wait_for` predicates times out under load rather than that the pane produced
a wrong value — but that is a hypothesis, not a measurement.

SCOPE: determine whether this is a bounded-wait-under-load problem in the test
(in which case `tools/check_test_wait_helpers` is the relevant instrument) or a
genuine ordering/state issue in `CommitsPane`'s live filter-bar/detail/copy path.
Prefer a mechanism fix over baselining; if it must be baselined first, the entry
in `tests/reproducible_flake_baseline.txt` needs this bead named as owner per that
file's header.

---

\## Flake report

- **Test:** `tests/ace/tui/test_commits_pane_interactions.py::test_commits_pilot_drives_live_filter_bar_detail_copy_and_toggles`
- **Repro:** `just check`

Failed once in each of two consecutive full-lane 'just check' runs on master ec048b168 in workspace sase_15 on 2026-08-18 (2 failed / 33801 passed / 13 skipped, 529.94s and 550.51s); passed on serial rerun on the identical tree in 3.89s. Parallel-only; ran on gw2. Not previously recorded: 'sase bead search' over the node ID, CommitsPane, commits_pane, and stitches-detail found no prior task.

## Notes

[2026-08-18T23:47:16Z · 074] RELATED: sase-ct — the retired umbrella for 'ACE TUI test fails under the full parallel run, passes in isolation'. DO NOT +1 or reopen it; its close reason mandates exactly this route (a narrow node-specific bead plus a RELATED note). This bead exists because of that policy.

[2026-08-18T23:47:32Z · 074] RELATED: sase-oz — the other node that failed in the same two 'just check' runs (test_ace_page_fast_startup_is_structurally_quiet, AcePage teardown race). Same runs, same lane, different mechanism: sase-oz is about background work outliving AcePage.__aexit__, this one fails inside the AcePage body. Listed as a run sibling, not a duplicate; worth skimming in case one AcePage-harness fix covers both.

[2026-08-18T23:47:48Z · 074] RELATED: sase-ni — 'Stabilize Vim normal-key containment tests under the full parallel lane'. The 45 errors in this bead's run 1 were all tests/ace/tui/widgets/test_vim_normal_key_containment.py and belong to that bead, not this one; all 45 passed on rerun. Recorded so nobody re-triages them here.

[2026-08-25T22:04:28Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ct

[2026-08-25T22:04:29Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-oz

[2026-08-25T22:04:30Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ni

## +1 Evidence

> **+1** by `sase-pv.land--3` · 2026-08-18 22:15:35 EDT
> **Observed since:** 2026-08-18 22:06:35 EDT
>
> Independent reproduction from a different workspace and a different tree, found by the sase-pv land agent running `just check-full` on master de06c55ca.
>
> EVIDENCE, 3 full-run failures after the baseline's 2026-08-15T17:22:27Z cutoff, each from a DIFFERENT workspace and head -- so this is not one agent's local contamination:
>   20260816T184725Z  head 0ec2018f1  ws sase_21  (73 failures in run)
>   20260817T225808Z  head 24f0c9539  ws sase_18  (3 failures in run)
>   20260818T233240Z  head ec048b168  ws sase_15  (2 failures in run)
> The third is the run this bead was filed from; the first two are prior, independent occurrences it did not know about, spanning three days.
>
> NOT REPRODUCED serially: 3/3 passes on master de06c55ca with `-p no:randomly`, 5.0-6.0s each. Parallel-lane only, consistent with the filing.
>
> IMPACT, which is what is new: the condition this bead's SCOPE anticipated has arrived. `just selection-health --fail-on-new-flake` -- the last step of `just check-full` -- now names this node as one of three reproducible flakes exceeding tests/reproducible_flake_baseline.txt, so it is red for every agent landing on this tree, not just for whoever draws the unlucky run. Per this bead's own instruction ("if it must be baselined first, the entry ... needs this bead named as owner per that file's header") I am adding the baseline entry under `# sase-qm`. That entry is debt to remove when the wait mechanism is fixed, not a resolution.

## Lineage

```mermaid
flowchart TD
    n0["sase-qm: test_commits_pilot_drives_live_filter_bar_detail_copy_and_toggles fails under the full parallel lane, passes on rerun [closed]"]
```
