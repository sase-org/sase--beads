# Bead: sase-25r.1.1 — Store what a run works on, and close it with the run

[Bead Pages](../README.md) / [sase-25r.1](sase-25r.1.md) / sase-25r.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-25r.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-25r.plan.md) · **Assignee:** `sase-25r.1.1` · **Size:** medium
**Created:** 2026-12-27 12:28:40 EST
**Plan:** [202612/attach\_existing\_bead.md](https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md)

## Description

core: add the immutable works_on field to sase-core beads, the close rule that delivers the named bead with the run, its recovery and relocation handling, and tests.

## Notes

[2026-12-27T18:15:56Z · sase-25r.1.1] PROPOSED FOLLOW-UP: Relocating a bead does not fix references to it in other streams — events/merge.rs rewrites works_on.bead_id, dependencies and links only inside the moved stream, and src/sase/bead/conflict_resolver.py merges one conflicted stream at a time. A task has no children, so for works_on the case that matters is always in another stream: if the named bead is renumbered while the run was created in the same unpublished batch, the run keeps the old ID, which is now someone else's bead, and a done close would deliver that one. Dependencies have the same gap today. It needs both beads unpublished at once, so it is rare. A fix would rewrite unpublished local events in the other streams using the relocation records.

## Dependencies

- **Blocks:** [sase-25r.1.2](sase-25r.1.2.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25r.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.1/README.md) | [sase-25r.1.1](sase-25r.1.1.md) | 0 |
