# Bead: sase-1cz — Allow @path attachments in bead descriptions and sase bead create

[Bead Pages](../README.md) / sase-1cz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ck.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ck.land/README.md) · **Size:** large
**Created:** 2026-09-29 23:51:09 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ck][1] | Follow-up proposed during the bead note attachments epic; its plan and phases define the attachment grammar, stores, and surfaces |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ck/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Extend the bead note attachment grammar (inline @<path> snapshots, @@ escapes, the content-addressed store, and the private sidecar upload) to bead descriptions. That covers sase bead create -d/-f and sase bead update -d. The description needs its own attachments manifest on the create and description-update wires, and rendering needs to match note chips and badges.


Epic sase-1ck deliberately left descriptions unchanged (plan phase note_cli: 'Leave close -r, snooze -r, and descriptions unchanged'). Descriptions use different core wires and field-update events than note_appended, so supporting them is a new design, not unfinished epic work.

## Lineage

```mermaid
flowchart TD
    n0["sase-1cz: Allow @path attachments in bead descriptions and sase bead create [ready]"]
```
