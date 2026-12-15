# Bead: sase-1cy — sase\_beads.md Notes And History omits @path note attachments, @@, and sase bead attach

[Bead Pages](../README.md) / sase-1cy

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ck.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ck.land/README.md) · **Size:** small
**Created:** 2026-09-29 23:50:42 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ck][1] | Follow-up proposed during the bead note attachments epic; its plan and phases define the attachment grammar, stores, and surfaces |
| related | [bead:sase-1iz][2] | Both correct sase_beads.md; one memory edit can address both |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ck/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1iz/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `sase_beads.md`

The "Notes And History" section should say that inside note text `@<path>` attaches a content-addressed snapshot of that file. It should also cover:

- `@@` escapes a literal `@` that would otherwise start a reference.
- A whole-argument `@file` still reads the note's prose from that file.
- `sase bead attach <id> <file|->...` attaches files without prose.
- `sase bead attachment list|path|open` exposes the snapshots.

Make the same edit to the init template `src/sase/main/init_memory/templates/memory-sase-beads.template.md`, then republish with `sase memory init` per the memory-write policy.

Proposed by sase-1ck.10, the ga phase of epic sase-1ck (bead note attachments). The epic plan named this memory update as a follow-up, and it was confirmed during the sase-1ck landing. `sase memory read sase_beads.md` currently has no mention of attachments.

## +1 Evidence

> **+1** by `sase-1d5.land` · 2026-09-30 16:36:21 EDT
> **Observed since:** 2026-09-30 15:44:24 EDT
>
> Independent confirmation from the sase-1d5 landing (master 7885562f54): the sase_beads memory still says nothing about attachments, and since sase-1d5 GA it should also point to the attachment visibility guidance (ga PROPOSED FOLLOW-UP #3 from sase-1d5.8). Attachments get an automatic audience (clean workspace files go public, uncertain ones private); agents pass -K/--private for anything sensitive, never pass -W/--public, and offer 'sase bead attachment publish' through /sase_gate; private protects bytes, not names or prose. The canonical text is in sase bead onboard, the attach/note --help epilogs, and src/sase/xprompts/skills/sase_new_task.md. Apply the same edit to src/sase/main/init_memory/templates/memory-sase-beads.template.md.

## Lineage

```mermaid
flowchart TD
    n0["sase-1cy: sase_beads.md Notes And History omits @path note attachments, @@, and sase bead attach [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1d5.land][1] | Candidate duplicate for sase-1d5.8 follow-up: beads memory pointer to attachment visibility guidance | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1d5.land/README.md

<!-- sase:referenced-by:end -->
