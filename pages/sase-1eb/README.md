# Bead: sase-1eb — Doctor/upkeep advice for git commit-graph and Git version to speed memory-history cold builds

[Bead Pages](../README.md) / sase-1eb

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1dr.land` · **Size:** large
**Created:** 2026-10-01 15:28:00 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ee][1] | Both target memory-history index speed: sase-1ee removes per-query git probes in sase-core; sase-1eb suggests git maintenance for cold builds |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ee/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Have sase doctor or an upkeep check suggest 'git commit-graph write --changed-paths' and Git >= 2.51 when memory-history cold index builds are slow. Only suggest; never run them automatically. docs/memory_history.md already documents the manual commands.

Listed in plan:202609/memory_history.md section 18 (Non-goals and follow-ups) and recorded by launch phase sase-1dr.12 as a PROPOSED FOLLOW-UP; the memory-history epic sase-1dr deliberately shipped without it, and its land agent triaged it here. (note #7, tooling item 1)

## Lineage

```mermaid
flowchart TD
    n0["sase-1eb: Doctor/upkeep advice for git commit-graph and Git version to speed memory-history cold builds [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3c.cld][1] | Research for TUI memory history design: follow-up context | 1 |
| read-by | [agent:research.3c.grk][2] | Need follow-up beads from memory-history epic that affect TUI design | 1 |
| read-by | [agent:research.3c.mus][3] | Need open follow-up scope for TUI history design to avoid duplicating planned work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.mus/README.md

<!-- sase:referenced-by:end -->
