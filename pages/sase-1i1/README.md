# Bead: sase-1i1 — Decide how memory task beads under %auto obtain human consent for memory decisions

[Bead Pages](../README.md) / sase-1i1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1hi.land` · **Size:** large
**Created:** 2026-10-08 05:19:30 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ji][1] | Same consent question: memory decisions auto-defaulted under %auto need a human path |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ji/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Memory task beads worked through `sase bead work` under %auto can never get a verified human consent for a memory decision. Their phase/task prompts are agent-written, so the plan's `requested:` quote never verifies, every memory decision clamps to off, and the memory change is filed as a follow-up again. Decide between (a) never auto-approving plans launched from `memory` task beads, so a human answers the memory decision in review, or (b) counting a human-created bead's description/title as human-authored text in sdd/plan_human_text.py (provenance-checked by bead creator).


This is a policy decision for Bryan about consent semantics. It goes beyond the Plan Decisions epic's fail-closed provenance contract (plan section 4), which deliberately counts only typed prompts, human feedback, and human Q&A text. Proposed by sase-1hi.9 (PROPOSED FOLLOW-UP #4).

## Lineage

```mermaid
flowchart TD
    n0["sase-1i1: Decide how memory task beads under %auto obtain human consent for memory decisions [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1l5][1] | Open %auto follow-ups for status report | 1 |
| read-by | [agent:research.0m.cld][2] | Identify existing %auto task beads that the recommended autonomy epics should absorb | 1 |
| read-by | [agent:research.0m.final][3] | Check status/scope of %auto-related task beads to decide which belong in pre-epic tales vs epics | 1 |
| read-by | [agent:research.0m.grk][4] | Need related %auto memory-consent bead for split scope | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1l5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.grk/README.md

<!-- sase:referenced-by:end -->
