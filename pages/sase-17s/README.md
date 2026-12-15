# Bead: sase-17s — Project awaits artifact links for agent-to-agent waits (%wait:\<agent\>)

[Bead Pages](../README.md) / sase-17s

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17o.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17o.land/README.md) · **Size:** large
**Created:** 2026-09-24 10:26:46 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-17o][1] | Epic that added the bead-only awaits relation this task extends to agent targets |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17o/README.md

<!-- sase:links:end -->

## Description

Project an artifact link for agent-to-agent waits. An agent launched with `%wait:<agent>` (or `%wait(<agent>)`) is published as a hood-snapshot `wait` relationship but produces no artifact link, unlike `%wait(bead=<id>)`, which since epic sase-17o projects `agent:<name> awaits bead:<id>` via the `agent-wait-bead` rule (src/sase/artifact_links/projection/_agent_wait_bead.py). Extend the projection-only `awaits`/`awaited-by` relation (sase-core crates/sase_core/src/artifact_link/relation.rs; recommended target kinds are currently ["bead"]) to accept `agent` targets, publish the waited-on agent names as portable metadata (or derive them from published hood snapshots), and add a projection rule emitting `agent:<waiter> awaits agent:<waited>`. The relation was deliberately named `awaits` so it can take agent targets. Proposed by phase bead sase-17o.2 (PROPOSED FOLLOW-UP #1).

---

\## Feature proposal

Project an artifact link for agent-to-agent waits. An agent launched with `%wait:<agent>` (or `%wait(<agent>)`) is published as a hood-snapshot `wait` relationship but produces no artifact link, unlike `%wait(bead=<id>)`, which since epic sase-17o projects `agent:<name> awaits bead:<id>` via the `agent-wait-bead` rule (src/sase/artifact_links/projection/_agent_wait_bead.py). Extend the projection-only `awaits`/`awaited-by` relation (sase-core crates/sase_core/src/artifact_link/relation.rs; recommended target kinds are currently ["bead"]) to accept `agent` targets, publish the waited-on agent names as portable metadata (or derive them from published hood snapshots), and add a projection rule emitting `agent:<waiter> awaits agent:<waited>`. The relation was deliberately named `awaits` so it can take agent targets. Proposed by phase bead sase-17o.2 (PROPOSED FOLLOW-UP #1).


Epic sase-17o scoped itself to bead waits only (plan agent_wait_bead_links.md, "Out of scope": agent-to-agent waits). Agent waits need a different metadata source (hood-snapshot wait relationships or a new portable field) plus a sase-core recommended-kinds change, so it is a separate, cross-repo feature.

## Lineage

```mermaid
flowchart TD
    n0["sase-17s: Project awaits artifact links for agent-to-agent waits (%wait:&lt;agent&gt;) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.8p.cld][1] | Audit open artifact-link defects for blog disclaimer evidence | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.8p.cld/README.md

<!-- sase:referenced-by:end -->
