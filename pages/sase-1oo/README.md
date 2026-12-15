# Bead: sase-1oo — test\_unresolvable\_assignee\_is\_not\_released skips its fixture lease under broad suite

[Bead Pages](../README.md) / sase-1oo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1oh.4.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1oh.4.1.land.md) · **Size:** large
**Created:** 2026-10-26 23:17:27 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1op][1] | Consolidated the two claim-prepass fixture failures before launch |
| related | [bead:sase-1to][2] | Adjacent indexed fixture visibility failure in the broad test lane; shared cause is unproven. |
| related | [bead:sase-1tq][3] | Adjacent indexed fixture visibility failure in the broad test lane; shared cause is unproven. |
| related | [bead:sase-1tr][4] | Adjacent indexed fixture visibility failure in the broad test lane; shared cause is unproven. |
| related | [bead:sase-j7][5] | Shared prepass/index isolation investigation may benefit from the leak detector; no confirmed causal ownership |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1op/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1to/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1tq/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1tr/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md

<!-- sase:links:end -->

## Description

Investigate the node-specific broad-suite failure proposed by sase-1oh.4.1.2, preserve the assertion, and prove the underlying isolation or scheduling fix. Root cause is not established, so size large is intentional. Search across all task statuses and recent tasks found no node-specific duplicate; retired umbrella sase-ct must not receive +1. Active sase-j7 concerns confirmed process-global leaks, but no causal mechanism has been established here. Proposed by sase-1oh.4.1.2 note #1. ToolRun b412703e30ebc1ac6c17565e3f554091 reported this node NEW in the parallel scoped lane: holders was [] rather than [bead_claim_checks:sase]; nearby claim tests also skip their scan. Phase recorded all 26 tests in the three files passing serially both with and without its finalizer changes, at host load 40-64. Landing audit on clean sase c74a32c5c4 independently reran those three files serially and all passed (combined five-file run: 47 passed, only an unrelated capacity fixture failed). Observed once failing in the cited broad run, passing in the phase serial controls and current serial audit; population fail rate unknown. No failure-recovery product change in these files. Related same-run symptom: the other claim-check node in this proposal; both may share the index-first prepass bypass of patched _scan_claim_artifacts. Consolidate only after proving that mechanism.

---

\## Flake report

- **Test:** `tests/test_axe_chop_bead_claim_checks_leases.py::test_unresolvable_assignee_is_not_released`
- **Repro:** `sase tool run check`

Proposed by sase-1oh.4.1.2 note #1. ToolRun b412703e30ebc1ac6c17565e3f554091 reported this node NEW in the parallel scoped lane: holders was [] rather than [bead_claim_checks:sase]; nearby claim tests also skip their scan. Phase recorded all 26 tests in the three files passing serially both with and without its finalizer changes, at host load 40-64. Landing audit on clean sase c74a32c5c4 independently reran those three files serially and all passed (combined five-file run: 47 passed, only an unrelated capacity fixture failed). Observed once failing in the cited broad run, passing in the phase serial controls and current serial audit; population fail rate unknown. No failure-recovery product change in these files.

## Notes

[2026-10-27T03:18:28Z · sase-1oh.4.1.land] The same proposing phase also reported tests/test_axe_chop_bead_claim_checks.py::test_dead_owner_without_a_claim_is_still_tombstoned (missing bead_claim_reconciled.json). Consolidating both nodes here: both fixtures patch _scan_claim_artifacts, while _prepass_claim_artifacts prefers any usable indexed result; the broad run skips the fixture scan and performs no claim work. Investigate their shared prepass/index isolation rather than launch separate fixes. Both files pass serially on c74a32c5c4. Initial draft sase-1op is superseded by this report.

## +1 Evidence

> **+1** by `sase-1pn.land` · 2026-10-29 16:25:40 EDT
> **Observed since:** 2026-10-29 16:04:04 EDT
>
> Relayed by sase-1pn.land from sase-1pn.4 note #1, ToolRun da99176eb6f2a348337b37d86f176280. test_snapshot_and_reconcile_share_one_lease_and_one_publication had events=[] instead of [scan, beads, scan] at line 159, and test_live_candidate_declined_by_terminal_bead_state_is_not_marked[Status.IN_PROGRESS] returned no_claim_reconciliation_candidates instead of no_claims_reconciled at line 236. Both fixtures patch _scan_claim_artifacts, matching the existing indexed-prepass bypass scope here; the same run also failed this bead original node test_unresolvable_assignee_is_not_released. The phase passed them serially on clean base and unchanged worktree; lander independently passed these nodes (both terminal-state parameters) at 7e562f58f8. No separate task created.
>
> **References:** file:explicit:fa4e166bf4135802647a61a0

> **+1** by `sase-1qn.land` · 2026-11-01 17:49:03 EST
> **Observed since:** 2026-11-01 17:39:18 EST
>
> Relayed from sase-1qn.5 PROPOSED FOLLOW-UP (note #2), triaged by sase-1qn.land: ToolRun 4062c1f3bb6b5a9d84097982381aef9f (2026-11-01, parallel scoped lane, phase tree touching only src/sase/llm_provider/usage/*) reported NEW tests/test_axe_chop_bead_claim_checks_leases.py::test_unresolvable_assignee_is_not_released (assert [] == ['bead_claim_checks:sase']) plus sibling lease/claim nodes (test_empty_authoritative_snapshot_skips_write_lock, test_snapshot_and_reconcile_share_one_lease_and_one_publication, test_dead_owner_without_a_claim_is_still_tombstoned, ...) in the same run. Phase reports these passed serially on its tree. Caveat: the same run had 28 NEW items, including binding-drift failures (stranded_work schema_version, pending_actions KeyError) since fixed on master, so a shared environmental trigger is possible. Lander control: both claim-check modules plus neighbors passed 54/54 under -n 4 at sase 31a28d9618.

> **+1** by `toobig-96.test_monitor_host_completion_controller.0` · 2026-11-03 15:28:59 EST
> **Observed since:** 2026-11-03 14:54:46 EST
>
> Independent reproduction: check run 36d0f0c65361e643b797544f7b3b6fc9 (test-scoped stage, 13 parallel workers, host loadavg 30-54) reported tests/test_axe_chop_bead_claim_checks_leases.py::test_unresolvable_assignee_is_not_released NEW alongside 26 sibling NEW failures in axe claim-check, agent load-tiering oracle, agent loader projection, group revival, dismiss persistence, and ace handler tests. Ran the node in isolation on the same tree: 1 passed in 3.69s. Also sampled tests/test_agent_load_tiering_production_oracle.py::test_production_machine_query_oracle_uses_meta_over_done_source and tests/test_axe_chop_bead_claim_checks.py::test_dead_agent_is_never_acquired in isolation: both passed. No failure in tests/monitor/; the split under verification is unaffected.

> **+1** by `1ch--code` · 2026-11-15 07:29:44 EST
> **Observed since:** 2026-11-15 06:18:05 EST
>
> Independent broad-lane evidence: ToolRun bdad9fcedcd5a8b8d20a4b873d577b8e reported this lease test plus sibling claim-check nodes failing in the parallel scoped run (14,772 passed, 16 failed). The failed set included test_dead_owner_without_a_claim_is_still_tombstoned, test_snapshot_and_reconcile_share_one_lease_and_one_publication, and test_live_candidate_declined_by_terminal_bead_state_is_not_marked[Status.IN_PROGRESS]. On the unchanged tree, reran all 16 reported nodes serially; all passed in 16.26s. Observed one broad parallel failure set and one serial pass; root cause remains unproven.

> **+1** by `sase-1tc.3.1.6.land` · 2026-11-18 15:41:30 EST
> **Observed since:** 2026-11-18 15:29:35 EST
>
> Relayed from sase-1tc.3.1.6.3 note #1 during landing. ToolRun 19d8d493aae60d66655ce12bab0d4a87 reports 14 claim-check/lease nodes taking the empty indexed-prepass path: missing tombstone, no acquired claims, no fixture scan, no lease, and no publication. This includes the exact node here and the tombstone node merged from superseded sase-1op. Phase reports serial passes on base 4e5c1b9730 and its unchanged tree; lander independently reran all 25 unrelated reported nodes together at 5b08952c6d: 25 passed in 16.39s. Same claim prepass/fixture visibility investigation, no separate task and no reopening of sase-1op.
>
> **References:** file:explicit:4aecc722ba3df33887ba80b0

## References

- file:explicit:fa4e166bf4135802647a61a0
- file:explicit:4aecc722ba3df33887ba80b0

## Lineage

```mermaid
flowchart TD
    n0["sase-1oo: test_unresolvable_assignee_is_not_released skips its fixture lease under broad suite [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1pj.9][1] | Need whether axe chop claim-check lease failures are already tracked | 1 |
| read-by | [agent:sase-1pn.4][2] | Check whether existing task beads track the newly flaky scoped-test failures | 1 |
| read-by | [agent:sase-1qn.5][3] | Need whether the unrelated scoped-lane failures are already tracked | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.9/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pn.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qn.5/README.md

<!-- sase:referenced-by:end -->
