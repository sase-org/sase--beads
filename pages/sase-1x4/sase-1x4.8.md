# Bead: sase-1x4.8 — Manual Escalate action in the stranded-resolve modal

[Bead Pages](../README.md) / [sase-1x4](README.md) / sase-1x4.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6f.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6f.plan.md) · **Assignee:** `sase-1x4.8` · **Size:** small
**Created:** 2026-12-11 20:38:06 EST · **Closed:** 2026-12-12 02:37:51 EST
**Plan:** [202612/escalation\_floors.md](https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors.md)

## Description

stranded-modal-escalate: add an Escalate choice for any stranded cause, backlog included, reusing the chop's launch helper, plus the already-escalated note.

## Notes

[2026-12-12T07:37:51Z · sase-1x4.8] Added Escalate (@xlarge) to the stranded-resolve modal for any cause including the backlog. It reuses reserve_strand_escalation_incident plus launch_strand_escalation so the chop cannot double-launch the episode. The choice disables with a reason when the leaf already has an incident, the last turn is at or above the floor, or no floor target exists, and re-stranded leaves show already escalated to <rung>. Verified with modal/unit tests, TZ=UTC PNG golden check (agents_stranded_resolve_modal_120x40), and sase tool run check.

## Dependencies

- **Depends on:** [sase-1x4.6](sase-1x4.6.md) ✓ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1x4.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.8/README.md) | [sase-1x4.8](sase-1x4.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7856fcc`](https://github.com/sase-org/sase/commit/7856fcc6b37c3ec06f67c5346d96294b9e1feaff) | feat(tui): add Escalate to the stranded-resolve modal | [sase-1x4.8](sase-1x4.8.md) | 2026-12-12 02:39:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1x4.8][1] | Need remaining notes, design file, and child status after truncated first read | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.8/README.md

<!-- sase:referenced-by:end -->
