# Bead: sase-13n — 9231c9352 broke test\_changed\_query\_incomplete\_load\_after\_reconcile\_rearms (history latch not reset on a changed query key)

[Bead Pages](../README.md) / sase-13n

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +12
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0nw](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0nw/README.md) · **Size:** medium
**Created:** 2026-09-20 08:02:42 EDT · **Closed:** 2026-09-20 17:27:29 EDT

## Description

\# CI failure: 9231c9352 broke test_changed_query_incomplete_load_after_reconcile_rearms

\## CI failure

- **Node:** `tests/ace/tui/test_lazy_tier2_reconcile_apply.py::test_changed_query_incomplete_load_after_reconcile_rearms`

Deterministic and bisected to one commit. The failing assertion is
`assert app._agents_seen_complete_history is False` (actual `True`) after `apply_load` receives an
incomplete tier1 load whose `history_query_key` differs from the cached complete-history key.

Bisect (2026-09-20, workspace sase_32, master `244442ee8`): swapping the six src files changed by
`9231c9352` (`fix(tui): stop incomplete bounded loads from replacing a larger cache`) back to their
parent versions (`_state_init_agents.py`, `_loading_apply.py`, `_loading_compute_merge.py`,
`_loading_compute_types.py`, `_loading_state.py`, `repro/invariants.py`) makes all 11 tests in the
file pass; with HEAD versions this one fails. `9231c9352` did not touch this test file.

Decide which side is wrong: either the new `_loading_apply.py` behaviour lost the rule "a changed
committed query cannot reuse another query's full-history latch" (a real regression: fix the
code), or the new keep-the-larger-cache behaviour is intended and this test's expectation is stale
(update the test with a justification). Do not just loosen the assertion.

---

\## CI failure

- **Node:** `tests/ace/tui/test_lazy_tier2_reconcile_apply.py::test_changed_query_incomplete_load_after_reconcile_rearms`

Deterministic and bisected: swapping the six src files changed by 9231c9352 back to their parent makes all 11 tests in the file pass; with HEAD versions this one fails every run, in isolation and in the full lane.

## Notes

[2026-09-20T17:43:17Z · 14--code] Supplementary evidence from the same family's conflict-repair turn, master 68d9e0f655: the node fails identically on a pristine 'git archive' export of 68d9e0f655 (PYTHONPATH pointed at that export's src, sase.__file__ verified) and on the merged tree, same assertion (assert app._agents_seen_complete_history is False, actual True, test_lazy_tier2_reconcile_apply.py:210). So the regression persists on the newer base and is independent of the Agents-tab sticky-panel change. It was the only failure (1 failed, 2218 passed) in the diff-scoped 'just test-scoped' lane, so it alone keeps 'just check' red for unrelated work.

[2026-09-20T21:27:29Z · sase-14n.2] Fixed the code side: 9231c9352 changed the complete-history latch gate in _loading_apply.py from latch-key mismatch (history_complete_for_query) to applied-roster-key mismatch (_cache_query_matches_load), so a changed-query incomplete tier1 load kept a stale latch whenever the applied key was unset/matching. Restored the latch-key gate; keep-the-larger-cache merge/applied-key tracking untouched. Verified: tests/ace/tui/test_lazy_tier2_reconcile_apply.py 11/11 pass (was 10/11, assert True is False at line 210), tests/test_agents_tab_apply_boundary.py 20/20 pass incl. mismatched-key-keeps-latch and changed-query-clears, ruff clean on the changed file.

## +1 Evidence

> **+1** by `sase-iu` · 2026-09-20 09:18:24 EDT
> **Observed since:** 2026-09-20 08:38:04 EDT
>
> Independently reproduced 2026-09-20 in workspace sase_33 at clean master 86ff62c08 (also with my 2-file diff stashed): tests/ace/tui/test_lazy_tier2_reconcile_apply.py::test_changed_query_incomplete_load_after_reconcile_rearms fails deterministically in isolation with 'assert True is False' on FakeAgentApp._agents_seen_complete_history. Surfaced when the diff-scoped lane escalated to the full suite during sase-iu.

> **+1** by `0ny--code` · 2026-09-20 09:31:48 EDT
> **Observed since:** 2026-09-20 08:31:47 EDT
>
> Independently reproduced on a stashed-clean tree at master 86ff62c08: tests/ace/tui/test_lazy_tier2_reconcile_apply.py::test_changed_query_incomplete_load_after_reconcile_rearms still fails with `assert True is False` on FakeAgentApp._agents_seen_complete_history. Deterministic in isolation with xdist disabled.

> **+1** by `0o0` · 2026-09-20 10:11:41 EDT
> **Observed since:** 2026-09-20 09:43:54 EDT
>
> Independently reproduced 2026-09-20 in workspace sase_32 at master 6087c0a8e; my diff touches none of the agents loading/query code. Run alone with -n0 -p no:randomly, tests/ace/tui/test_lazy_tier2_reconcile_apply.py::test_changed_query_incomplete_load_after_reconcile_rearms fails at line 210 with 'assert True is False' on FakeAgentApp._agents_seen_complete_history. It fails identically in the parallel tests/ace + tests/service run (12 pre-existing failures there). Found while verifying the sase-11y.7 gate repair.

> **+1** by `0nv.f0--code` · 2026-09-20 10:50:48 EDT
> **Observed since:** 2026-09-20 09:53:14 EDT
>
> Independent reproduction (2026-09-20, service_git_credentials plan work): tests/ace/tui/test_lazy_tier2_reconcile_apply.py::test_changed_query_incomplete_load_after_reconcile_rearms fails identically with my change applied and with it stashed on clean master 52b028394, and when run alone.

> **+1** by `sase-135.land` · 2026-09-20 12:10:55 EDT
> **Observed since:** 2026-09-20 10:44:34 EDT
>
> Independent reproduction as sase-135 land agent on clean master 9a56fc1294 (workspace sase_10): tests/ace/tui/test_lazy_tier2_reconcile_apply.py::test_changed_query_incomplete_load_after_reconcile_rearms fails with 'assert True is False' on app._agents_seen_complete_history at tests/ace/tui/test_lazy_tier2_reconcile_apply.py:210 (the two preceding asserts on _agents_history_reconcile_pending and _agents_history_reconcile_armed_mono pass). Deterministic: failed in a full 'just test' run, again in the full-escalated 'just test-scoped' lane, and again in isolation. Unrelated to epic sase-135, which touches no ACE/TUI history code.

> **+1** by `sase-zr.7.land` · 2026-09-20 12:18:14 EDT
> **Observed since:** 2026-09-20 09:42:37 EDT
>
> Independently reproduced by the sase-zr.7 land agent on 2026-09-20 at master 6087c0a8e in the full just test-scoped lane (43678 passed, 4 failed): test_changed_query_incomplete_load_after_reconcile_rearms is one of the four. Originally surfaced by epic phase sase-zr.7.3, whose diff touches none of the six files 9231c9352 changed.

> **+1** by `14--code` · 2026-09-20 13:07:00 EDT
> **Observed since:** 2026-09-20 11:17:37 EDT
>
> Independently reproduced 2026-09-20 on host apollo, workspace sase_17, master 624a29ea72: the node fails with 'assert app._agents_seen_complete_history is False' (actual True) at test_lazy_tier2_reconcile_apply.py:210, identically with my unrelated Agents-tab working-tree changes stashed and applied (run alone, ~5s).

> **+1** by `15--code` · 2026-09-20 13:23:24 EDT
> **Observed since:** 2026-09-20 11:34:29 EDT
>
> Independently reproduced 2026-09-20 in workspace sase_19 at master e99bd48ac4: tests/ace/tui/test_lazy_tier2_reconcile_apply.py::test_changed_query_incomplete_load_after_reconcile_rearms fails at 'assert app._agents_seen_complete_history is False' (actual True), in the scoped lane and in a targeted run on a clean tree (my diff stashed).

> **+1** by `sase-11y.8` · 2026-09-20 13:40:37 EDT
> **Observed since:** 2026-09-20 10:31:28 EDT
>
> Independently reproduced during a sase-11y.8 rebase-conflict repair: tests/ace/tui/test_lazy_tier2_reconcile_apply.py::test_changed_query_incomplete_load_after_reconcile_rearms fails deterministically (assert True is False on _agents_seen_complete_history) both in isolation and in the diff-scoped lane, and also on a detached checkout of pristine origin/master 68d9e0f65 with PYTHONPATH pointed at that tree's src.

> **+1** by `15.w0--code` · 2026-09-20 14:54:01 EDT
> **Observed since:** 2026-09-20 13:33:27 EDT
>
> Independently reproduced 2026-09-20 at master HEAD 15763853b (workspace sase_10): tests/ace/tui/test_lazy_tier2_reconcile_apply.py::test_changed_query_incomplete_load_after_reconcile_rearms fails. It failed in the full 'just test-scoped' run and again in a targeted run over its file group on a pristine tree (my working-tree changes stashed), so it is deterministic on master and unrelated to my docs/YAML-only diff.

> **+1** by `0o9--code` · 2026-09-20 17:02:29 EDT
> **Observed since:** 2026-09-20 16:06:42 EDT
>
> Independent reproduction 2026-09-20 on origin/master ec7dbbfdf (workspace sase_32): test_changed_query_incomplete_load_after_reconcile_rearms still fails deterministically with `assert True is False` on app._agents_seen_complete_history. It fails in the escalated full lane and in isolation, and identically with all local changes stashed. Master has advanced past the SHA in the description (244442ee8) and the failure persists, consistent with the 9231c9352 bisect.

> **+1** by `sase-11y.10.1.2` · 2026-09-20 17:25:49 EDT
> **Observed since:** 2026-09-20 14:38:49 EDT
>
> Independent repro 2026-09-20: 'assert app._agents_seen_complete_history is False' (actual True) fails in isolation on a pristine export of origin/master ec7dbbfdf and on ec7dbbfdf+sase-11y.10.1.2; deterministic, unaffected by the service_host flag removal.

## Lineage

```mermaid
flowchart TD
    n0["sase-13n: 9231c9352 broke test_changed_query_incomplete_load_after_reconcile_rearms (history latch not reset on a changed query key) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-14n.15.land][1] | Parent epic readiness recheck | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md

<!-- sase:referenced-by:end -->
