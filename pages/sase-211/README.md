# Bead: sase-211 — bob-cli: allow bob agents refuse --clear on closed tasks

[Bead Pages](../README.md) / sase-211

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** small
**Created:** 2026-12-19 09:03:57 EST

## Description

Consolidates the closed-task half of sase-1yx.4.1.5 (sase-1yx.4 note #12; the unanchored half was resolved by intake anchoring before refusing) and sase-1yx.4.1.7 (sase-1yx.4 note #22). Verified in bob-cli `src/native/agents/refuse.rs:131`: `if lane.is_closed()` returns `task_closed` unconditionally before checking `--clear`.

---

\## Bug

- **Location:** `bob-cli src/native/agents/refuse.rs:131`

Write a `⚠️ AGENT:` refusal row under an open task with `bob agents refuse`, mark the task Done (`[x]`) or Cancelled (`[-]`), then run `bob agents refuse --clear --task <loc>`: bob exits with `task_closed` and leaves the stale refusal row in place.

A refused task closed by Bryan retains its managed `⚠️ AGENT:` child row permanently until archive even though the bridge forgets the request.

## Lineage

```mermaid
flowchart TD
    n0["sase-211: bob-cli: allow bob agents refuse --clear on closed tasks [open]"]
```
