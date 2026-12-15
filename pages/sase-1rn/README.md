# Bead: sase-1rn — Evaluate a Salvage & Commit recovery action for hijacked agents

[Bead Pages](../README.md) / sase-1rn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1qz.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qz.land/README.md) · **Size:** large
**Created:** 2026-11-07 05:11:10 EST

## Description

Proposed by land phase sase-1qz.11 (note #5) of epic sase-1qz (Agent Hijack, plan:202611/agent_hijack.md), which deferred "Salvage & Commit".

Recovery actions today either keep the work in the held workspace for a successor (Escalate/Continue/Instruct) or snapshot and release it (Restart/Edit/Dismiss). Neither lets the user keep the stalled agent's partial work as a commit without running another agent turn. Shape: evaluate a recovery action that commits the hijacked turn's changes across the primary and linked repos through the host-owned finalizer path (agents never commit), then releases the workspace, so partial progress lands without a successor.

---

\## Feature proposal

Add a recovery action that commits a hijacked turn's changes across primary and linked repos through host-owned finalizers, then releases the workspace, so partial progress lands without a successor turn.

The hijack epic scoped recovery to keep-work successors and snapshot-gated release; committing salvaged work touches host completion and was explicitly deferred.

## Lineage

```mermaid
flowchart TD
    n0["sase-1rn: Evaluate a Salvage & Commit recovery action for hijacked agents [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.gem][1] | candidate evaluation for 7 highest impact task beads | 1 |
| read-by | [agent:sase-1qz.land][2] | Verify follow-up link and status after timed-out command | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qz.land/README.md

<!-- sase:referenced-by:end -->
