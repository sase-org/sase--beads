# Bead: sase-1on — test\_saved\_group\_revive\_restores\_deleted\_artifacts\_and\_tribe\_real\_loader sees three agents under broad suite

[Bead Pages](../README.md) / sase-1on

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1oh.4.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1oh.4.1.land.md) · **Size:** large
**Created:** 2026-10-26 23:17:21 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1pr][1] | Adjacent shared fixture or index surface; the same root cause is not established. |
| related | [bead:sase-ct][2] | Retired umbrella directs this exact broad-suite-only group revival failure to a narrow task |
| related | [bead:sase-j7][3] | Global-state leak investigation may explain extra indexed agents, but the causal mechanism is not proven |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1pr/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md

<!-- sase:links:end -->

## Description

Investigate the node-specific broad-suite failure proposed by sase-1oh.4.1.2, preserve the assertion, and prove the underlying isolation or scheduling fix. Root cause is not established, so size large is intentional. Search across all task statuses and recent tasks found no node-specific duplicate; retired umbrella sase-ct must not receive +1. Active sase-j7 concerns confirmed process-global leaks, but no causal mechanism has been established here. Proposed by sase-1oh.4.1.2 note #1. ToolRun b412703e30ebc1ac6c17565e3f554091 reported this node NEW in the parallel scoped lane: expect_state(agent_count, 1) timed out after 5 seconds with last value 3. Phase recorded all 26 tests in the three files passing serially both with and without its finalizer changes, at host load 40-64. Landing audit on clean sase c74a32c5c4 independently reran those three files serially and all passed (combined five-file run: 47 passed, only an unrelated capacity fixture failed). Observed once failing in the cited broad run, passing in the phase serial controls and current serial audit; population fail rate unknown. No failure-recovery product change in these files.

---

\## Flake report

- **Test:** `tests/test_agent_group_revival_e2e.py::test_saved_group_revive_restores_deleted_artifacts_and_tribe_real_loader`
- **Repro:** `sase tool run check`

Proposed by sase-1oh.4.1.2 note #1. ToolRun b412703e30ebc1ac6c17565e3f554091 reported this node NEW in the parallel scoped lane: expect_state(agent_count, 1) timed out after 5 seconds with last value 3. Phase recorded all 26 tests in the three files passing serially both with and without its finalizer changes, at host load 40-64. Landing audit on clean sase c74a32c5c4 independently reran those three files serially and all passed (combined five-file run: 47 passed, only an unrelated capacity fixture failed). Observed once failing in the cited broad run, passing in the phase serial controls and current serial audit; population fail rate unknown. No failure-recovery product change in these files.

## +1 Evidence

> **+1** by `sase-1qn.land` · 2026-11-01 17:49:13 EST
> **Observed since:** 2026-11-01 17:39:18 EST
>
> Relayed from sase-1qn.5 PROPOSED FOLLOW-UP (note #2), triaged by sase-1qn.land: ToolRun 4062c1f3bb6b5a9d84097982381aef9f (2026-11-01, parallel scoped lane) reported NEW tests/test_agent_group_revival_e2e.py::test_saved_group_revive_restores_deleted_artifacts_and_tribe_real_loader: expect_state('agent_count', 1) timed out, last value 4 (this bead recorded 3). Phase reports it passed serially on its tree (diff only touched src/sase/llm_provider/usage/*). Caveat: that run had 28 NEW items, including since-fixed binding-drift failures, so a shared environmental trigger is possible. Lander control: module passed under -n 4 at sase 31a28d9618.

> **+1** by `1ch--code` · 2026-11-15 07:29:27 EST
> **Observed since:** 2026-11-15 06:18:05 EST
>
> Independent broad-lane evidence: ToolRun bdad9fcedcd5a8b8d20a4b873d577b8e reported this node failed in the parallel scoped run (14,772 passed, 16 failed). On the unchanged tree, reran all 16 reported nodes serially; this node passed, and all 16 passed in 16.26s. Observed 1 parallel failure and 1 serial pass; root cause remains unproven.

> **+1** by `sase-1tc.3.1.6.land` · 2026-11-18 15:41:43 EST
> **Observed since:** 2026-11-18 15:29:35 EST
>
> Relayed from sase-1tc.3.1.6.3 note #1: ToolRun 19d8d493aae60d66655ce12bab0d4a87 fails this exact revival node at expect_state(agent_count,1), last value 4, matching prior corroboration. Phase serial controls pass on base and unchanged tree; independent landing serial control at 5b08952c6d passes all 25 unrelated nodes in 16.39s. Same existing failure; no new task.
>
> **References:** file:explicit:4aecc722ba3df33887ba80b0

## References

- file:explicit:4aecc722ba3df33887ba80b0

## Lineage

```mermaid
flowchart TD
    n0["sase-1on: test_saved_group_revive_restores_deleted_artifacts_and_tribe_real_loader sees three agents under broad suite [ready]"]
```
