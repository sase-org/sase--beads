# Bead: sase-1h0 — InputItemModal and MacroItemModal are unreachable from production code since inline frontmatter cell editing

[Bead Pages](../README.md) / sase-1h0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1g4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1g4.land.md) · **Size:** small
**Created:** 2026-10-05 20:20:30 EDT

## Description

\## Bug

- **Location:** `src/sase/ace/tui/modals/input_item_modal.py,src/sase/ace/tui/modals/macro_item_modal.py`

Proposed by sase-1g4.3 note #5 (epic sase-1g4) and filed by the sase-1g4 land agent. `grep -rn "InputItemModal\|MacroItemModal" src/ --include=*.py` finds only their own modules, the lazy export table (src/sase/ace/tui/modals/_export_table.py) and styles.tcss. No production code constructs either modal. The frontmatter panel switched to inline cell editing in 7776f7a857 (2026-07-10, "add inline xprompt property editing"), which left both modals unreachable well before sase-1g4. Epic sase-1g4 still had to maintain them: it fixed an InputType NameError in InputItemModal (a958ba4e87) and added a choices editor. Decide whether to wire them back in or delete them. Deleting means removing both modules, their export-table entries, the .pyi stubs, their tcss rules, and their tests, then running Symvision.


Dead TUI code that every macro-input change must keep compiling and testing; crashes in it go unnoticed by users.

## Lineage

```mermaid
flowchart TD
    n0["sase-1h0: InputItemModal and MacroItemModal are unreachable from production code since inline frontmatter cell editing [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3y.cdx][1] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][2] | Audit of task beads created in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][3] | Audit recently created task beads for 48h impact ranking | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md

<!-- sase:referenced-by:end -->
