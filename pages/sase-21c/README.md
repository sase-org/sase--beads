# Bead: sase-21c — sase-bob: tolerate unnamed STARTING rows in SaseClient.agents() during manual refresh

[Bead Pages](../README.md) / sase-21c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** small
**Created:** 2026-12-19 09:20:00 EST

## Description

Proposed by phase sase-1yx.5 (rollout-2, note #6). Verified in `sase-bob/src/bob_sase/sase_client.py:124-126`: `SaseAgent.from_json` raises `SaseError(f'{context}: an agent row has no name')` when any row in `sase agent list -j -a` lacks a name.

---

\## Bug

- **Location:** `sase-bob src/bob_sase/sase_client.py:124-126 (SaseAgent.from_json)`

While any unrelated `STARTING` agent row has `name: null` in `sase agent list -j -a`, run `sase bob refresh`: `SaseClient.agents()` raises `SaseError: an agent row has no name` and aborts before refreshing any targeted agent notes.

Transient unnamed `STARTING` rows from unrelated SASE launches break manual `sase bob refresh` until the unrelated agent finishes initializing.

## Lineage

```mermaid
flowchart TD
    n0["sase-21c: sase-bob: tolerate unnamed STARTING rows in SaseClient.agents() during manual refresh [open]"]
```
