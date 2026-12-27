# Bead: sase-25r.1.1 — Store what a run works on, and close it with the run

[Bead Pages](../README.md) / [sase-25r.1](sase-25r.1.md) / sase-25r.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-25r.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-25r.plan.md) · **Assignee:** `sase-25r.1.1` · **Size:** medium
**Created:** 2026-12-27 12:28:40 EST · **Closed:** 2026-12-27 13:52:07 EST
**Plan:** [202612/attach\_existing\_bead.md](https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md)

## Description

core: add the immutable works_on field to sase-core beads, the close rule that delivers the named bead with the run, its recovery and relocation handling, and tests.

## Notes

[2026-12-27T18:15:56Z · sase-25r.1.1] PROPOSED FOLLOW-UP: Relocating a bead does not fix references to it in other streams — events/merge.rs rewrites works_on.bead_id, dependencies and links only inside the moved stream, and src/sase/bead/conflict_resolver.py merges one conflicted stream at a time. A task has no children, so for works_on the case that matters is always in another stream: if the named bead is renumbered while the run was created in the same unpublished batch, the run keeps the old ID, which is now someone else's bead, and a done close would deliver that one. Dependencies have the same gap today. It needs both beads unpublished at once, so it is rare. A fix would rewrite unpublished local events in the other streams using the relocation records.

[2026-12-27T18:52:07Z · sase-25r.1.1] sase-core now stores works_on {bead_id, close}, refuses bad targets at creation, and closes the named bead with the run on both the direct and the delegated path. Failed-close recovery returns a delivered bead to ready and leaves its dependency alone; relocation rewrites works_on inside the moved stream. New bindings: bead_create_supports_works_on, and bead_delivered_by(close_reason), which returns the run ID or None. Creation also refuses a close value other than when_done or never. READ_MODEL_REDUCER_VERSION went from 3 to 4, so each bead cache rebuilds once. Verified with sase tool run check in sase-core (run de9434975353d9d70c1f7a752ed21b86, exit 0), with new tests for every table row core owns on both close paths. Not done here: sase-core-revision.txt is unmoved, which is the surfaces phase.

## Dependencies

- **Blocks:** [sase-25r.1.2](sase-25r.1.2.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25r.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.1/README.md) | [sase-25r.1.1](sase-25r.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@37a8d4d`](https://github.com/sase-org/sase-core/commit/37a8d4d9db04195c418d2d6855bc80f7b5ed25c9) | feat(bead): close the bead a run works on together with the run | [sase-25r.1.1](sase-25r.1.1.md) | 2026-12-27 13:52:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25r.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-25r.1.2][2] | Need notes from the finished core phase | 1 |
| read-by | [agent:sase-25r.1.3][3] | Check sibling phase status and notes | 1 |
| read-by | [agent:sase-25r.1.7][4] | See sibling phase scope/notes for the cards phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.7/README.md

<!-- sase:referenced-by:end -->
