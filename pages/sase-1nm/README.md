# Bead: sase-1nm — Settle a sudo gate from a preserved on-disk ledger without rerunning commands

[Bead Pages](../README.md) / sase-1nm

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.134--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.134.md) · **Size:** large
**Created:** 2026-10-23 10:53:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-12w][1] | Detached sudo already writes ledger.json before finalize; this feature would settle from that preserved ledger instead of re-executing. |
| related | [bead:sase-1nl][2] | Both are recovery follow-ups from plan:202610/sudo_large_ledger_settlement.md: one unblocks settlement of a completed ledger, the other avoids rerunning after a preserved ledger exists. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-12w/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1nl/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

After a detached sudo runner has written a valid `ledger.json`, Bryan should be able to settle the gate from that preserved ledger without re-running the selected commands. Today `sase sudo answer --run` always re-executes, and a failed finalize leaves the gate pending even when the on-disk ledger is complete.

This is outside the large-ledger settlement work: that change only trims oversized tails so a completed ledger can pass the 64 KiB approve-input bound, and it publishes a finalize-failure notification. Rerun-on-reapproval semantics were an explicit non-goal of `plan:202610/sudo_large_ledger_settlement.md`.

---

\## Feature proposal

After ledger.json exists, sase sudo answer and finalize should be able to settle from that preserved ledger without re-executing the selected commands.

plan:202610/sudo_large_ledger_settlement.md only fits oversized tails and notifies on finalize failure; rerun-on-reapproval semantics were an explicit non-goal.

## Lineage

```mermaid
flowchart TD
    n0["sase-1nm: Settle a sudo gate from a preserved on-disk ledger without rerunning commands [ready]"]
```
