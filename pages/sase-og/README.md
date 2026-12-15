# Bead: sase-og — test\_derived\_only\_collision\_returns\_composed\_template fails under the full parallel lane, passes in isolation

[Bead Pages](../README.md) / sase-og

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-o8.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-o8.land.md) · **Size:** large
**Created:** 2026-08-17 09:25:38 EDT · **Closed:** 2026-08-24 13:29:10 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | retired umbrella for 'ACE TUI test fails under the full parallel lane, passes in isolation'. Its close policy explicitly forbids +1/reopen and routes new nodes into narrow, node-named tasks like this one; re-measure with just test-conten... |
| related | [bead:sase-ke][2] | closed task for the sibling node tests/ace/tui/modals/test_snippet_name_modal.py::test_matches_filter_order_and_tab_completion in this same file, same full-parallel/pass-isolation signature. It was settled by adding a reproducible-flake... |
| related | [bead:sase-lh.2][3] | closed phase bead whose 2026-08-14 note is the earliest recorded observation of this exact node failing under runner contention while passing standalone. |
| related | [bead:sase-oe][4] | task filed the same day by the sase-o9 land agent for an ACE TUI node that also times out waiting on an async modal under the full parallel lane (5s expect_modal on PluginActionConfirmModal). Different file, but the same bounded-wait-und... |
| related | [bead:sase-ol][5] | sibling node-specific 'passes in isolation, fails under the full parallel lane' tasks. This one differs in kind: it is a render-convergence race in a PNG snapshot's settle path rather than process-global state leaking between tests, so i... |
| related | [bead:sase-p9][6] | sibling load-only flake filed from the same epic (sase-p2.2). Same class (a fixed wall-clock wait that is not enough under the full parallel lane) but a different root cause and a different wait: sase-og is a pause(0.25) on an async moda... |
| related | [bead:sase-r3][7] | a Textual modal test whose fixed pause(0.25) read of an async verdict fails under a loaded lane; if this node settles the modal the same way, one bounded-wait fix retires both. |
| related | [bead:sase-r7][8] | another test_snippet_name_modal.py node that fails under the full parallel lane and passes in isolation (test_derived_only_collision_returns_composed_template). |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ke/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lh/sase-lh.2.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-oe/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ol/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-p9/README.md
[7]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-r3/README.md
[8]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-r7/README.md

<!-- sase:links:end -->

## Description

tests/ace/tui/modals/test_snippet_name_modal.py::test_derived_only_collision_returns_composed_template fails intermittently under the whole-suite parallel lane and passes immediately in isolation.

MOST RECENT REPRODUCTION: 2026-08-17T10:55Z, epic phase sase-o8.2 (durable common-placeholder context store). Diff under test was src/sase/history/prompt_placeholders.py plus tests/history/test_prompt_placeholders.py -- no ACE TUI, snippet, or modal code. The scoped lane escalated to the full suite: 31864 passed, 2 failed. This node's failure signature is a stalled modal verdict: after the test's pause(0.25) the modal verdict still read 'Checking ⇥ todo in ...' instead of the expected composed-template result, i.e. the derived-name collision check had not resolved yet. An isolation re-run of the same node passed.

EARLIER INDEPENDENT OBSERVATION: phase sase-lh.2 (2026-08-14) recorded this same node failing in a scoped/full runner alongside another node, noting 'both pass standalone and touch files untouched by this phase' and asking whether the runner needs stronger isolation or resource limits under multi-agent contention.

SIGNATURE: the assertion is a fixed pause(0.25) waiting on an async collision/derivation check. Under a loaded parallel lane 0.25s is not enough for the worker to settle, so this looks like an attempt-unbounded wait rather than cross-test state leakage -- distinguishing it from the process-global-state class. tools/check_test_wait_helpers exists precisely to catch pause-based waits (sase-iy.3 migrated a batch of them); worth checking whether this node's wait is inside that tool's blind spot.

SCOPE: reproduce with 'just test-contention tests/ace/tui/modals/test_snippet_name_modal.py' (and a whole-suite repeat if file-scoped contention stays green, as it did for sase-mv), then either replace the pause(0.25) with a bounded wait-until helper or, if the node proves to be cross-test poisoning instead, root-cause the leak. Decide explicitly whether it belongs in tests/reproducible_flake_baseline.txt if it cannot be fixed by mechanism -- that is how sibling node sase-ke was finally settled.

IMPACT: every agent whose tree reaches the escalated full lane can go red on a node unrelated to its diff, then has to re-run in isolation to prove it.

PROPOSED BY: closed phase bead sase-o8.2 (PROPOSED FOLLOW-UP note), routed here by the sase-o8 land agent. Size large: no root cause is confirmed yet and the pause-vs-leak question has to be measured first.

## Notes

[2026-08-17T13:29:16Z · sase-o8.land] RELATED: sase-ct — retired umbrella for 'ACE TUI test fails under the full parallel lane, passes in isolation'. Its close policy explicitly forbids +1/reopen and routes new nodes into narrow, node-named tasks like this one; re-measure with just test-contention and tests/reproducible_flake_baseline.txt per that policy.

[2026-08-17T13:29:43Z · sase-o8.land] RELATED: sase-ke — closed task for the sibling node tests/ace/tui/modals/test_snippet_name_modal.py::test_matches_filter_order_and_tab_completion in this same file, same full-parallel/pass-isolation signature. It was settled by adding a reproducible-flake baseline entry rather than by mechanism, so its history is the precedent for how this node may end up resolved and worth reading before choosing a fix.

[2026-08-17T13:30:14Z · sase-o8.land] RELATED: sase-lh.2 — closed phase bead whose 2026-08-14 note is the earliest recorded observation of this exact node failing under runner contention while passing standalone.

[2026-08-17T13:30:29Z · sase-o8.land] RELATED: sase-oe — task filed the same day by the sase-o9 land agent for an ACE TUI node that also times out waiting on an async modal under the full parallel lane (5s expect_modal on PluginActionConfirmModal). Different file, but the same bounded-wait-under-contention shape as this node's pause(0.25); a mechanism fix for one may cover both.

[2026-08-18T03:49:17Z · sase-p8.land] RELATED OBSERVATION from the sase-p8 land agent (2026-08-18): a sibling node in the same module, tests/ace/tui/modals/test_snippet_name_modal.py::test_new_trigger_returns_empty_starting_body, failed once under a full 32,922-test parallel run and passed in isolation on the same tree (master c033ca4c4). Same module, same lane-dependent shape as this bead's node. Recording here rather than as a separate bead because whoever roots out the cause for test_derived_only_collision_returns_composed_template should check whether the two share it — if they do not, this sibling needs its own node-specific bead per the sase-ct retirement policy.

[2026-08-18T15:18:45Z · bryanbugyi34@gmail.com] Snoozed until 2026-08-21T11:18:45-04:00 (in 3d). Also wakes at 1 more +1 (2 total). Reason: Deferred from triage.

[2026-08-19T02:15:10Z · sase-pv.land--3] Reopened by +1 threshold: reached 2 +1s while snoozed until 2026-08-21T11:18:45-04:00.

[2026-08-25T22:02:40Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ct

[2026-08-25T22:02:41Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ke

[2026-08-25T22:02:42Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-lh.2

[2026-08-25T22:02:43Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-oe

## +1 Evidence

> **+1** by `sase-p2.land` · 2026-08-17 22:59:18 EDT
> **Observed since:** 2026-08-17 22:43:18 EDT
>
> INDEPENDENT REPRODUCTION 2026-08-18T00:45Z by epic phase sase-p2.2 (prompt repo-mention highlighting, epic sase-p2). just check-full's full lane reported 1 failed / 32586 passed / 12 skipped, the single failure being this node with the same signature already recorded here: after the test's pause(0.25) the modal verdict still read 'Checking ⇥ todo in …sase.yml…' instead of the composed-template result. Isolated re-run passed immediately. Diff under test was src/sase/ace/tui/{repo_mention_catalog.py,widgets/_prompt_repo_mentions.py,actions/_startup_prompt_catalog.py} plus src/sase/xprompt/repo_mention_catalog.py — no snippet, modal, or snippet-name-analysis code — so this is a third independent observation on an unrelated diff, reinforcing the fixed-pause-under-load diagnosis over cross-test state leakage.

> **+1** by `sase-pv.land--3` · 2026-08-18 22:15:10 EDT
> **Observed since:** 2026-08-18 22:06:35 EDT
>
> Independent reproduction of the SAME defect on a second node in the same module: tests/ace/tui/modals/test_snippet_name_modal.py::test_new_trigger_returns_empty_starting_body. Found by the sase-pv land agent while running `just check-full` on master de06c55ca.
>
> MECHANISM CONFIRMED, not inferred. That node is test_snippet_name_modal.py:108-136, and line 121 is a bare `await pilot.pause(0.25)` immediately followed by asserting `"Create ⇥ todo" in modal.query_one("#snippet-name-verdict", Static).render().plain`. That is the identical fixed-pause-on-an-async-verdict shape this bead already describes for test_derived_only_collision_returns_composed_template: under a loaded lane 0.25s is not enough for the collision/derivation worker to settle, so the verdict is still "Checking ⇥ todo in ..." when the assertion reads it. One remediation -- replace the fixed pause with a bounded wait on the settled verdict -- fixes both nodes, so this is the same root cause, not merely the same file.
>
> EVIDENCE, 4 full-run failures after the baseline's 2026-08-15T17:22:27Z cutoff, across two workspaces and four distinct heads:
>   20260816T055210Z  head 3a783a411  ws sase_17  tree dirty  (130 failures in run)
>   20260817T011647Z  head 4819a0314  ws sase_17  tree dirty  (2 failures in run)
>   20260818T033312Z  head c033ca4c4  ws sase_12  tree dirty  (10 failures in run)
>   20260818T234410Z  head 11f78656d  ws sase_12  TREE CLEAN  (sole failure in the run)
> The last record is the strongest: a clean tree where this node was the only failure in the entire full lane, so it is not collateral of someone's in-progress edit.
>
> NOT REPRODUCED serially: 3/3 passes on master de06c55ca with `-p no:randomly`, 1.4s each. Parallel-lane only, same as this bead's existing signature.
>
> IMPACT, which is new: this node has now crossed the flake-baseline gate's bar. `just selection-health --fail-on-new-flake` -- the last step of `just check-full` -- is red on it, so it blocks landings rather than merely annoying runs. I am adding a baseline entry naming this bead as owner for both nodes per tests/reproducible_flake_baseline.txt's header; the entries are debt for whoever fixes the wait.

## Lineage

```mermaid
flowchart TD
    n0["sase-og: test_derived_only_collision_returns_composed_template fails under the full parallel lane, passes in isolation [closed]"]
```
