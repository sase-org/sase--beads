# Bead: sase-26n — Keep the clan occupancy mark when folding rebuilds the Agents tree

[Bead Pages](../README.md) / sase-26n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26a--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26a.md) · **Size:** medium
**Created:** 2026-12-28 06:59:04 EST

## Description

At 178ce6bd99, project_mixed_agent_tree calls project_clan_tree, which replaces existing synthetic containers. It preserves runtime order but drops the capacity aggregate installed by refresh_runner_slot_context. Members retain their charges. This reproduces without a queue budget, fleet rows or any widget rendering. Preserve the distinct-claim accounting semantics when rebuilding, including when membership changes. Cover a fold cycle and avoid introducing I/O into refiltering.

---

\## Bug

- **Location:** `src/sase/ace/tui/models/_agent_tree_clan.py (project_mixed_agent_tree, project_clan_tree), agent_runner_slots.py (_apply_clan_capacity_aggregates)`

Open the Agents tab with a charged running clan and expand with l. The charge can disappear until the next report. Independently, use make_base_agent("research.one", "20260717100000") from tests.ace.tui.models._agent_tree_clan_status_helpers, set pid=4124 and artifacts_dir="/example/artifacts/ace-run/20260717100000", call rows=project_clan_tree([agent]) and refresh_runner_slot_context(rows, effective_limit=8, is_pid_live=lambda _: True). The container has capacity_state="holding" and capacity_charged=1.0. project_mixed_agent_tree(rows, [])[0] has None for both fields while the member still holds 1.0.

Folding one clan can hide the current charge of every running clan until the machine report is reapplied.

## Lineage

```mermaid
flowchart TD
    n0["sase-26n: Keep the clan occupancy mark when folding rebuilds the Agents tree [open]"]
```
