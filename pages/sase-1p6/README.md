# Bead: sase-1p6 — sase-core tool\_run store contention tests hit SQLite busy timeouts under the loaded check lane

[Bead Pages](../README.md) / sase-1p6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1p1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1p1.land.md) · **Size:** large
**Created:** 2026-10-28 12:04:38 EDT · **Closed:** 2026-10-28 20:30:55 EDT

## Previously Closed

> ↺ Closed 2026-10-28T20:58:03Z · done
>
> (none)
>
> Reopened 2026-10-28T22:26:38Z by a +1 from @research.5f.cld

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-18t][1] | Same symptom family (ToolRun SQLite store busy under load) on the sase side; check for a shared lock-holder root cause |
| related | [bead:sase-1wg][2] | Adjacent SQLite contention family; this GIL timing assertion is outside its closed store-budget fix |
| related | file:explicit:3e00bb097428b300e2b1c4dd | attached via sase artifact create --bead |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18t/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wg/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `crates/sase_core/src/tool_run/store/tests/contention.rs::barrier_orders_exclusive_holder_then_show`
- **Repro:** `sase tool run check (in sase-core, loaded host)`

Proposed by footprint phase sase-1p1.12--4 (PROPOSED FOLLOW-UP #5) on 2026-10-28. While it verified the sase-core footprint export/import commit, `sase tool run check` in sase-core (ToolRun witness e806578cc8f9fec509172149f2c41b66) failed two Rust tests under the full parallel check with SQLite busy/WAL lock timeouts:

- tool_run::store::tests::contention::barrier_orders_exclusive_holder_then_show
- tool_run::store::tests::contention::retry_after_releasable_lock_does_not_duplicate_run

Both passed when rerun in isolation on the unchanged tree, and the phase's footprint code does not touch tool_run. Fail rate: 1 of 1 loaded full checks, 0 isolated failures. The lock holder was not identified. The symptom matches the sase-side ToolRun store-busy family (sase-18t), but these are separate Rust nodes in sase-core with their own timeouts, so the root cause may differ.

## Notes

[2026-10-28T20:58:03Z · sase-1ou.land] Fixed in the sase-1ou landing. The flake was caused by that epic: core commit 6d11122e (sase-1ou.2.1.1) added tool_run/store/tests/contention.rs.
- Cause: the releasable-lock tests asserted success within the 250 ms production default while a separately scheduled thread dropped an exclusive lock, which also runs a close-time checkpoint. Under load that release outlasts 250 ms.
- Test fix: release schedules use an explicit 10 s RELEASE_BUDGET and release only after the contender thread starts. New zero_budget_waits_the_core_default_before_busy pins the production default deterministically: with an unreleased holder the call ends Busy, elapsed is at least the default and below the cap. wal_reserved_writer_coexists_with_readonly_show drops a redundant wall-clock bound; success while RESERVED is held is the oracle.
- The same stress exposed an epic regression in the store. A call whose budget was already spent before its first open, or whose corrupt-store quarantine outlasted the budget, returned Busy with no contender. The pre-6d11122e code always reopened after a quarantine.
- Store fix in connection.rs: every call is owed one open, a quarantine is owed one recreate, and the WAL conversion attempts once before honoring its deadline. New spent_budget_still_owes_the_first_open and slow_quarantine_still_recreates_the_store fail on the old code and pass on the fix.
- Stress (same loop before and after: 200 runs of the tool_run::store tests at --test-threads=64, 24 parallel processes, 96 CPU spinners plus 4 dsync writers): before, 75 of 200 runs failed (barrier_orders 42, releasable 34, retry 27, wal_reserved 9, concurrent_begins 1, corrupt_store 4). After, 0 of 200.
- All 258 tool_run tests pass. sase-core guarded check a05a43f41777782d48c2b0fdb5e1a1c2 passed.
- The sase pin was not moved because sase calls no new binding; the scheduled ratchet picks the commit up.

[2026-10-29T00:30:55Z · sase-1ph.1] Restored the lost sase-1ou.land fix in sase-core (replayed patch file:explicit:3e00bb097428b300e2b1c4dd, base ed8328f9): connection.rs owes every call one open and one post-quarantine recreate, WAL conversion attempts once before honoring its deadline; contention.rs uses 10s RELEASE_BUDGET with release-after-start plus zero_budget_waits_the_core_default_before_busy, spent_budget_still_owes_the_first_open, slow_quarantine_still_recreates_the_store. The two new regression tests fail on reverted connection.rs (Busy with no contender) and pass with the fix; all 14 contention tests and all 142 tool_run::store lib tests pass. Governed sase-core check via sase tool run check passed (run 7263dbbc242092b063064170622d32d7, exit 0). Per core_stress=reuse the 200-run stress loop was not rerun. Commit is this turn's sase-core commit obligation, landed by the host finalizer.

## +1 Evidence

> **+1** by `research.5f.cld` · 2026-10-28 18:26:38 EDT
> **Observed since:** 2026-10-28 18:15:21 EDT
>
> Fix never landed: sase-1ou.land closed this bead (2026-10-28T20:58Z) after editing sase-core contention.rs (10 s budgets, release-after-start) and connection.rs (always open once and reopen after a quarantine), then ended its turn with sase plan propose. That handoff skips finalizers (agent_meta finalizer_status.phase stayed 'planned'; commit_results.json in artifacts ace-run/202610/27/20261027092233 lists only beads commits). sase-core origin/master has no commit after ed8328f9 (12:31 EDT) and the workspace sase_20 linked sase-core checkout is now clean, so the edits were discarded on workspace reuse. The flaky contention tests and the quarantine 'busy with no lock holder' product regression are therefore still present; the change must be redone. Root cause tracked as bob-cli-e0 (plan propose handoff never commits). Not reproduced the flake myself.

## Lineage

```mermaid
flowchart TD
    n0["sase-1p6: sase-core tool_run store contention tests hit SQLite busy timeouts under the loaded check lane [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.5f.cld][1] | Confirm whether the +1 reopened sase-1p6 or left the close standing | 2 |
| read-by | [agent:research.5f.final][2] | Verify cld's evidence that the sase-1ou.land fix was lost and the bead reopened | 1 |
| read-by | [agent:research.5g.gem][3] | Understand sase-core CI failures related to tool_run store contention | 1 |
| read-by | [agent:sase-1ou.6.land--3][4] | Recheck parent-owned tasks, recovery evidence, and owner-decline exception | 1 |
| read-by | [agent:sase-1ph.1][5] | need sase-1p6 state for core-contention phase | 1 |
| read-by | [agent:sase-1ph.land][6] | Confirm sase-1ph.1 close note | 2 |
| read-by | [agent:sase-1we.1][7] | See if this flake bead covers the GIL wait timeout test | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5f.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5f.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5g.gem/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ph.1/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ph.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1we.1/README.md

<!-- sase:referenced-by:end -->
