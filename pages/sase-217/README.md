# Bead: sase-217 — sase-bob: cancel drafted bead on pre-claim tag removal or task close instead of revoking to triage

[Bead Pages](../README.md) / sase-217

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** medium
**Created:** 2026-12-19 09:11:09 EST

## Description

Proposed by phase sase-1yx.4.1.8 (forwarded on sase-1yx.4 note #25; also noted in sase-1yx.4.1.10 note #35). Verified in `sase-bob/src/bob_sase/draft.py:459-461,531-532`: when a request's tag is removed or its task is closed before claim, `_hold(drafted, CHANGED)` leaves the drafted bead open, so `launch_gate`'s 24h revoke promotes it to `ready` and raises a TaskTriage gate for a request Bryan already cancelled.

---

\## Bug

- **Location:** `sase-bob src/bob_sase/draft.py:459-461,531-532 and launch_gate.py revoke path`

Draft a bob task bead (`RESERVED -> DRAFTED`), then remove `#agent` or close the Bob task before the claim step runs: `draft.py` transitions the ledger row to `HELD (changed)` and leaves the open bead intact, so after `held_revoke_hours` (24 h) revoke moves the bead to `ready` instead of closing it `canceled` and marking the ledger `dropped`.

Raises spurious TaskTriage gates for Bob tasks whose `#agent` tag Bryan already removed or whose task Bryan already closed before claim.

## Lineage

```mermaid
flowchart TD
    n0["sase-217: sase-bob: cancel drafted bead on pre-claim tag removal or task close instead of revoking to triage [open]"]
```
