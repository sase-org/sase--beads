# Bead: sase-2bj — Suggest the selected Agents row's bead in the : panel

[Bead Pages](../README.md) / sase-2bj

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-2ba.plan--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-2ba.plan.md) · **Size:** small
**Created:** 2027-01-01 22:32:56 EST

## Description

In the `:` panel on the Agents tab, a command that takes a bead ID (`bead show `, `bead note `) should suggest the selected row's bead first.

Part of this exists. `selected_entity_values()` in `src/sase/ace/tui/command_line/sources.py` marks and ranks the selected row's own `phase_bead_id`, `bead_id`, or the bead in its name. Two things are missing:

1. It looks only at the row itself. A later turn, a monitor, a gate, a workflow step, a swarm member or a clan row records no bead of its own, so nothing is suggested. Use `bead_to_view(row, rows)` from `src/sase/ace/tui/models/row_bead.py`, the rule behind `,v`. Use the archived run while the Archive is open, as `actions/agents/_view_bead.py` does.
2. Selected values only rank candidates that the bead provider returned. When that provider returns nothing (sase-19y), or leaves the bead out, the selected bead must still be offered as a candidate.

Keep the lookup in memory: it can run on each key typed in the panel.

Done when: with a swarm member selected, typing `:bead show ` offers its clan's bead first, and a row without a bead adds nothing.

---

\## Feature proposal

When an argument that takes a bead ID is typed in the : panel on the Agents tab, suggest the bead of the selected row first, by the same rule as the ,v key.

sase-2ba opens the bead card with ,v and does not touch the : panel. Its approved plan asks for this as a separate small task.

## Lineage

```mermaid
flowchart TD
    n0["sase-2bj: Suggest the selected Agents row's bead in the : panel [open]"]
```
