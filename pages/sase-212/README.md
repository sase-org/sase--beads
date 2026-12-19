# Bead: sase-212 — bob-cli: classify managed warning rows (⚠️ AGENT: and ⚠️ GMAIL ROUTE:) in task\_children and task\_block\_layout

[Bead Pages](../README.md) / sase-212

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** medium
**Created:** 2026-12-19 09:04:21 EST

## Description

Proposed by phase sase-1yx.4.1.5 (forwarded on sase-1yx.4 note #13). Verified in bob-cli that `task_children` and `task_block_layout` do not classify `⚠️ AGENT:` or `⚠️ **GMAIL ROUTE:**` rows as managed children.

---

\## Bug

- **Location:** `bob-cli src/native/task_children and src/native/task_block_layout`

Place a managed `⚠️ AGENT:` or `⚠️ **GMAIL ROUTE:**` direct child row under a task and trigger a first-req scoop or tidy operation: layout treats the row as an authored loose note and can file it into a NOTES drawer, after which `bob agents refuse` (matching direct children only) appends a second row and leaves the scooped copy stale.

Causes stale scooped refusal/warning rows and duplicate `⚠️ AGENT:` rows under tasks touched by tidy or req scoops.

## Lineage

```mermaid
flowchart TD
    n0["sase-212: bob-cli: classify managed warning rows (⚠️ AGENT: and ⚠️ GMAIL ROUTE:) in task_children and task_block_layout [open]"]
```
