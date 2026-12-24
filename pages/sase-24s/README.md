# Bead: sase-24s — sase-core: moving a bead off a duplicate ID leaves other beads' links pointing at the wrong bead

[Bead Pages](../README.md) / sase-24s

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-24k.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.land/README.md) · **Size:** medium
**Created:** 2026-12-24 17:03:06 EST

## Description

Found by the `sase-24k.1` land agent while checking a proposal from `sase-24k.1.3`.

Two clones can mint the same top-level bead ID before either one pushes. The second one to
push gets its bead moved to a free ID. `split_duplicate_creations` and `remapped_event` in
sase-core `crates/sase_core/src/bead/events/merge.rs` rewrite the IDs in the moved bead's
own stream only. A link that another bead of that clone holds to the moved bead lives in
that other bead's stream, so it keeps the old ID. After the merge that link points at the
bead that won the ID, which has nothing to do with it.

`sase-24k.1` repairs the links that sase-bob writes itself. This task is about every other
writer, such as `sase artifact link add bead:<B> implements bead:<new>` before the new bead
is pushed. Check dependencies held by other beads as well: `remap_dependency` runs only on
the moved stream too.

Fix direction: when a bead is moved, also rewrite the link and dependency targets that this
clone's unpushed events in other streams hold for the old ID. Events that were already on
the remote must stay as they are, because they mean the bead that won.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/bead/events/merge.rs split_duplicate_creations, remapped_event`

Clone two copies of one bead store that both hold bead P. In the left copy create X and add the link P implements X, then commit. In the right copy create Y, which gets the same ID as X, and push. Run run_managed_sync_worker on the left copy. X moves to a new ID, and P still says it implements the old ID, which is now Y.

A bead claims to implement or supersede an unrelated bead, and the moved bead loses the link. It needs an ID race between two clones.

## Lineage

```mermaid
flowchart TD
    n0["sase-24s: sase-core: moving a bead off a duplicate ID leaves other beads' links pointing at the wrong bead [open]"]
```
