# Bead: sase-1e6 — Review watermark in the memory changes feed: N new since you last reviewed, per scope

[Bead Pages](../README.md) / sase-1e6

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1dr.land` · **Size:** large
**Created:** 2026-10-01 15:26:52 EDT · **Closed:** 2026-10-03 05:48:33 EDT

## Description

\## Feature proposal

Persist a per-scope review watermark for the memory changes feed (sase memory history with no selector, and the Memory panel C binding), and show 'N new since you last reviewed' per scope, with a way to advance the watermark.

Listed in plan:202609/memory_history.md section 18 (Non-goals and follow-ups) and recorded by launch phase sase-1dr.12 as a PROPOSED FOLLOW-UP; the memory-history epic sase-1dr deliberately shipped without it, and its land agent triaged it here. (note #2)

## Notes

[2026-10-03T09:48:33Z · sase-1ev.land] Absorbed by epic sase-1ev: sase-1ev.11 (a582a422eb) added the sase-core per-scope review watermark, its bindings, the CLI feed header '● N new since you last reviewed', and -m/--mark-reviewed; sase-1ev.12 (0676975ef3) added the Changes-lens review chip, unreviewed-row dots, m to mark reviewed, and the Config hub MEMORY sub-tab badge. Verified on master by the sase-1ev land agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-1e6: Review watermark in the memory changes feed: N new since you last reviewed, per scope [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3c.cdx][1] | Check the previously filed memory history follow-up boundaries to avoid recommending duplicate scope as new work | 1 |
| read-by | [agent:research.3c.cld][2] | Research for TUI memory history design: follow-up context | 1 |
| read-by | [agent:research.3c.final][3] | Check status/scope of memory-history follow-ups to sequence the TUI design | 2 |
| read-by | [agent:research.3c.grk][4] | Need follow-up beads from memory-history epic that affect TUI design | 1 |
| read-by | [agent:research.3c.mus][5] | Need open follow-up scope for TUI history design to avoid duplicating planned work | 1 |
| read-by | [agent:sase-1ev.land][6] | Absorbed-bead bookkeeping for the sase-1ev landing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.mus/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ev.land/README.md

<!-- sase:referenced-by:end -->
