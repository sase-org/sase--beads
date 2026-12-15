# Bead: sase-1ea — More memory-history surfaces: path@rev refs for sase pager, side-by-side diffs at 190+ columns, per-host rendered home instruction history

[Bead Pages](../README.md) / sase-1ea

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1dr.land` · **Size:** large
**Created:** 2026-10-01 15:27:46 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1en][1] | Adjacent memory-history surface work (path@rev refs, side-by-side diffs, home instruction history); touches the same history surfaces |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1en/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Three related history surfaces: (1) path@rev refs accepted by sase pager to open a file at a revision; (2) a side-by-side diff layout in the pager diff view when the terminal is at least 190 columns wide; (3) history of per-host rendered home instruction files (the deployed output, not only the chezmoi source).

Listed in plan:202609/memory_history.md section 18 (Non-goals and follow-ups) and recorded by launch phase sase-1dr.12 as a PROPOSED FOLLOW-UP; the memory-history epic sase-1dr deliberately shipped without it, and its land agent triaged it here. (note #6)

## Lineage

```mermaid
flowchart TD
    n0["sase-1ea: More memory-history surfaces: path@rev refs for sase pager, side-by-side diffs at 190+ columns, per-host rendered home instruction history [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3c.cdx][1] | Check the previously filed memory history follow-up boundaries to avoid recommending duplicate scope as new work | 1 |
| read-by | [agent:research.3c.cld][2] | Research for TUI memory history design: follow-up context | 1 |
| read-by | [agent:research.3c.grk][3] | Need follow-up beads from memory-history epic that affect TUI design | 1 |
| read-by | [agent:research.3c.mus][4] | Need open follow-up scope for TUI history design to avoid duplicating planned work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.mus/README.md

<!-- sase:referenced-by:end -->
