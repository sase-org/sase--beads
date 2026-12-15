# Bead: sase-1xd — Withheld escalation boundary is lost for good when its gate creation fails once

[Bead Pages](../README.md) / sase-1xd

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1x4.11.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1x4.11.land.md) · **Size:** medium
**Created:** 2026-12-12 10:08:40 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1x4.11][1] | Gap left open by the escalation-floors landing; its plan kept this replay path unchanged |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1x4/sase-1x4.11.md

<!-- sase:links:end -->

## Description

\## Bug

When a failed or stopped escalation republishes its withheld question or plan and creating that gate raises an error (as opposed to the process dying), the boundary is lost for good.

`publish_gate_turn` settles the new gate member as `failed` with no bundle. The gate id is derived from the incident id, so every later chop pass finds that member, and `_finish_existing_gate_turn` refuses it: "request id already belongs to a failed gate turn that never published". The human never gets the question or plan, and the chop reports `check_error` on every pass.

Crashes are already handled: `adopt_existing_gate` (`src/sase/agent/_escalation_publish_existing.py`) finds a published gate, and a member that is still pending is resumed.

Design point: retrying under a fresh gate id is the obvious fix, but a persistent failure would then add one failed row per one-minute pass. It needs a bounded retry (for example an attempt count on the ledger's publishing claim) and then a fallback the human will see, such as the inbox notification.

Found while landing epic sase-1x4.11, whose plan deliberately kept this replay path unchanged.

---

\## Bug

- **Location:** `src/sase/gate_turn/transaction.py:_finish_existing_gate_turn, reached from src/sase/agent/_escalation_publish_orchestrator.py`

Patch sase.gate_turn.transaction.create_gate to raise OSError once, then call publish_boundary on a failed question incident three times. Pass 1 raises OSError; passes 2 and 3 raise GateTurnError: request id already belongs to a failed gate turn that never published.

Any transient failure (full disk, lock timeout) during a republish silently drops a human decision and leaves the escalation chop in check_error.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xd: Withheld escalation boundary is lost for good when its gate creation fails once [ready]"]
```
