# Bead: sase-1xg — Enter does nothing on the focused Machines, Memory, and Snippets lists, though all three panes bind it

[Bead Pages](../README.md) / sase-1xg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xa.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xa.land.md) · **Size:** small
**Created:** 2026-12-12 12:30:32 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1p8][1] | Its dead Enter key puts tui:machines.show_agents on the first Footprint review's Cold list |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1p8/README.md

<!-- sase:links:end -->

## Description

Proposed by epic phase sase-1xa.2 (note #2); reproduced by the sase-1xa land agent on master 4420f8a9ff.

Three Admin Center panes bind Enter in `default_config.yml`, but Enter does nothing while the pane's list has focus, which is the default. Textual's `OptionList` has its own `enter` binding and consumes the key before the pane's binding is checked. None of the three panes handles the `OptionList.OptionSelected` message that results.

- Machines: `machines.show_agents` (`enter`). This is its only default key, so the action cannot be reached by keyboard at all.
- Memory: `memory.follow_link` (`enter,l`). `l` works.
- Snippets: `snippets.follow_relation` (`enter,l`). `l` works.

`tui:machines.show_agents` is on the Footprint deletion list for 2026-12-26 with no recorded use. That row means "the key is broken", not "nobody wants it".

Fix: handle `OptionList.OptionSelected` in each pane, run the action, and record it with `note_scoped_key(self, "<action>")`, as `ProjectListControllerMixin.on_option_list_option_selected` and the Tool Runs pane already do. Give the three IDs a `measured_from` day in `src/sase/footprint/overlay.yml` (see "After fixing broken recording" in `docs/contribute/footprint.md`). Add a pilot test for each pane that presses Enter on the focused list. The existing tests call the action directly or press `l`, so they miss this.

---

\## Bug

- **Location:** `src/sase/ace/tui/modals/machines_pane.py (MachinesPane), memory_pane.py (MemoryPane), snippets_panel.py (SnippetsPane)`

Mount MachinesPane with one enrolled machine, focus #machines-list, and press f and then enter: only show_agents_filter runs. Mount SnippetsPanel with alpha calling beta, press tab and then enter: the selection stays on alpha, while tab and then l moves to beta.

Show agents on the Machines pane cannot be reached by keyboard. Enter is advertised but dead in the Memory and Snippets panes.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xg: Enter does nothing on the focused Machines, Memory, and Snippets lists, though all three panes bind it [ready]"]
```
