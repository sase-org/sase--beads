# Bead: sase-20m — A live toobig-bg waiter remains blocked on a dismissed completed predecessor

[Bead Pages](../README.md) / sase-20m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zz.6.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.6.land/README.md) · **Size:** large
**Created:** 2026-12-19 00:15:25 EST

## Description

Check the dependency identity and terminal-state lookup for toobig-bg.test_commit_expectation_acceptance.0 (20261218061825, clan generation 20261216011726). The waiter is live with an agent and epic wait for toobig-bg.test_settlement_followup.0 and no epic follows. A direct agent lookup finds a DONE dismissed record dated Dec 16, unlike the active-only list. Determine whether this is a missing new instance, wrong generation or a failure to recognize settled work. Verify whether and why it inhibits future split batches. Preserve correct waits on actual active work, add regression coverage and give a safe recovery path. Separate from splitting the two files in Master Gate 50441916346. No process was stopped.

---

\## Bug

- **Location:** `toobig_split dependency waits and wait_checks on athena`

Use sase agent list -j to find toobig-bg.test_commit_expectation_acceptance.0 in WAITING with wait_for_epics_of and waiting_for naming toobig-bg.test_settlement_followup.0. Run sase agent show on each name. At 05:14 UTC Dec 19 the waiter PID 1868729 was alive, and the predecessor showed DONE (dismissed).

Split maintenance appears stalled on a stale dependency while lint blocks the release.

## Lineage

```mermaid
flowchart TD
    n0["sase-20m: A live toobig-bg waiter remains blocked on a dismissed completed predecessor [open]"]
```
