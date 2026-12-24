# Bead: sase-24h — Agents tree can attach a monitor to another project when parent timestamps coincide

[Bead Pages](../README.md) / sase-24h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-24c.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.land/README.md) · **Size:** medium
**Created:** 2026-12-24 04:41:43 EST

## Description

sase-24c.1 is responsible for independently securing its own note routing. This task concerns general row ordering and runtime links only. sort_and_reorder buckets every follow-up under its parent timestamp and pops the bucket for the first matching parent. _attach_runtime_children attaches the same bucket to the last matching parent. The keys predate this epic (15f780e6198 and 6b28f7eda6f). Scope relationships to their owner and project using existing session/workflow facts. Test both orders and retain valid synthetic roots and concrete steps that share a suffix within one session.

---

\## Bug

- **Location:** `src/sase/ace/tui/models/_agent_ordering.py sort_and_reorder, _append_followup_subtree, _attach_runtime_children`

At 23ab0a3f65 use the fixtures in tests/ace/tui/models/test_row_bead.py. Take root, turn, monitor = _session("worker", bead_on="0"). Add other = _row("stranger", 1, project_file="/projects/beta/beta.sase", agent_session="stranger", bead_id="beta-42"). In _loaded(root, turn, monitor, other), other.runtime_children contains worker--mon, despite its different session and project. With other first, worker--mon sorts immediately after stranger. Both parent rows have raw_suffix 20261223120001.

Unrelated local sessions from different projects can display each other’s children and inherit incorrect runtime links.

## Lineage

```mermaid
flowchart TD
    n0["sase-24h: Agents tree can attach a monitor to another project when parent timestamps coincide [open]"]
```
