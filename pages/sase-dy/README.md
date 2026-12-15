# Bead: sase-dy — Eliminate the intermittent concurrent bead-mutation lock timeout

[Bead Pages](../README.md) / sase-dy

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-dd.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-dd.land/README.md) · **Size:** medium
**Created:** 2026-08-01 14:40:19 EDT · **Closed:** 2026-08-05 15:00:46 EDT

## Description

Proposed by sase-dd.7 after full-suite verification. The regression test test_concurrent_bead_mutations_wait_past_the_old_lock_timeout intermittently reproduces a ValueError after waiting 5000 ms for the exclusive bead-store lock, even with the explicit-size test setup added later by sase-dr.2. Reproduce under contention, determine whether the implementation or test deadline is wrong, and make the concurrency contract deterministic without hiding genuine lock starvation. The latest land audit reproduced one failed worker while all Artifacts Beads integration tests passed.

## Notes

[2026-08-02T14:31:08Z · s0] Consolidating duplicate sase-e2, which reported the same node test_concurrent_bead_mutations_wait_past_the_old_lock_timeout. Additional evidence carried over from sase-e2: 13-worker just test on 2026-08-02 failed the node after 103.37s with two mutation workers exhausting the 12,000ms exclusive-lock timeout, passing alone in 3.67s; and reporter ro independently reproduced it in a 16-worker just check on 2026-08-02, failing after 31.71s while 25,371 tests passed and passing alone in 3.40s. sase-e2 was sized medium.

## +1 Evidence

> **+1** by `sase-e9.land` · 2026-08-02 13:30:44 EDT
>
> Proposed by phase sase-e9.1: the same test_concurrent_bead_mutations_wait_past_the_old_lock_timeout failed in two full-suite load runs with 12,000ms exclusive-lock timeouts, then passed alone; the epic-level note also records an independent 2026-08-02 recurrence that passed alone (3.51s call). This corroborates the canonical unrelated contention task from epic sase-e9's land audit.

## Lineage

```mermaid
flowchart TD
    n0["sase-dy: Eliminate the intermittent concurrent bead-mutation lock timeout [closed]"]
```
