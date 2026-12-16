# Bead: sase-1z5 — Carry the epic-plan phase id on phase beads and the work-plan wire

[Bead Pages](../README.md) / sase-1z5

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yu.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.land/README.md) · **Size:** medium
**Created:** 2026-12-15 20:17:01 EST

## Description

\## Feature proposal

Carry the epic-plan phase id on phase beads and the work-plan wire. Epic sase-1yu's
optout-launch labels an opted-out phase's stamp `source: plan:<ref>#<phase>`. It gets
`<phase>` by parsing the slug prefix of the phase bead's description (or the generated
"Phase `<id>` in approved epic plan" pointer), and falls back to the bead id. That needs
a bead read at launch. A sase-core `phase_id` field on `IssueWire` and
`PhaseAssignmentWire` (set by `epic_from_plan`) would make the label exact without the
read. This is a sase-core wire change: binding, `sase-core-revision.txt` pin bump, and
legacy events without the field (see docs/rust_backend.md).

Proposed by phase bead sase-1yu.8 (note #1), epic sase-1yu.


The current description-prefix lookup works and is tested, so epic sase-1yu's opt-out is
complete without it. A new sase-core wire field with its own pin bump is a separate wire
change.

## Lineage

```mermaid
flowchart TD
    n0["sase-1z5: Carry the epic-plan phase id on phase beads and the work-plan wire [open]"]
```
