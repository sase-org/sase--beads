# Bead: sase-1kb — Retire artifacts\_agent\_pane\_retired

[Bead Pages](../README.md) / sase-1kb

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `artifacts_agent_pane_retired`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jm.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.8/README.md) · **Size:** small
**Created:** 2026-10-12 12:25:00 EDT

## Flag

- **Key:** `artifacts_agent_pane_retired`
- **Remove by date:** `2027-01-10`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Artifacts has no Agent sub-tab: Stitch becomes digit 1 and agent history lives in the Agents tab Archive

---

\## Feature flag `artifacts_agent_pane_retired` · sunset

- **On:** Artifacts has no Agent sub-tab: Stitch becomes digit 1 and agent history lives in the Agents tab Archive
- **Off:** the Artifacts Agent sub-tab returns unchanged as the first sub-tab

**Remove when:** the Artifacts Agent pane code is deleted through its own removal change once saved-query migration has landed and no goldens reference the Agent sub-tab

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Lineage

```mermaid
flowchart TD
    n0["sase-1kb: Retire artifacts_agent_pane_retired [open]"]
```
