# Bead: sase-213 — bob-cli: consume sync-restored #agent family tag on exact bob agents bind claim retry

[Bead Pages](../README.md) / sase-213

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** small
**Created:** 2026-12-19 09:04:45 EST

## Description

Proposed by phase sase-1yx.4.1.8 (forwarded on sase-1yx.4 note #26). Verified in bob-cli `src/native/agents/bind.rs:294`: when `already_linked` is true, `bind` skips tag consumption so a sync-restored `#agent` next to the claim's own link remains on the line and causes intake to hold the request `changed`. Either re-consume a family tag on exact claim retry in bob-cli or distinguish a pre-terminal restored tag from a post-terminal explicit re-tag in sase-bob.

---

\## Bug

- **Location:** `bob-cli src/native/agents/bind.rs (already_linked claim retry path)`

Claim a task with `bob agents bind --state claimed --origin dispatch`, restore `#agent` next to the claim's own link (simulating a sync restore), and re-run the exact same claim command: `bob agents bind` returns `changed: false` and leaves `#agent` on the task line.

Sync-restored `#agent` tags on already-claimed tasks remain visible and push the active request into `held (changed)` instead of cleanly converging.

## Lineage

```mermaid
flowchart TD
    n0["sase-213: bob-cli: consume sync-restored #agent family tag on exact bob agents bind claim retry [open]"]
```
