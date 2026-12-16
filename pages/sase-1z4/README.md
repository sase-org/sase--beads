# Bead: sase-1z4 — Show a phase's expect\_commit opt-out in sase bead read/show text output

[Bead Pages](../README.md) / sase-1z4

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yu.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.land/README.md) · **Size:** small
**Created:** 2026-12-15 20:16:51 EST

## Description

\## Feature proposal

Render a phase's commit opt-out in human bead output. `sase bead read` and `sase bead show`
print nothing for a phase whose `expect_commit` is false; only `--format json` carries
`"expect_commit": false` (added by epic sase-1yu, sase-core `IssueWire`). Add a one-line
marker near the SIZE line, for example `Commit: optional (plan opt-out)`, so land agents
auditing `NO COMMIT` phase notes (the `bd/land_epic` audit sentence) can see which phases
were intentionally commit-optional. Bead pages may want the same marker.

Proposed by phase bead sase-1yu.7 (note #1), epic sase-1yu.


Epic sase-1yu's optout phases were scoped to carrying `expect_commit` from plans through
the wire to the launch stamp. Human bead rendering was not part of the approved plan, and
the opt-out already shows on the agent's `no commit (optional)` surfaces.

## Lineage

```mermaid
flowchart TD
    n0["sase-1z4: Show a phase's expect_commit opt-out in sase bead read/show text output [open]"]
```
