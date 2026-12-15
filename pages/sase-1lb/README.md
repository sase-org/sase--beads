# Bead: sase-1lb — Agent Clan glossary strand says members run in parallel; 87% of clans are %wait-layered

[Bead Pages](../README.md) / sase-1lb

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.4j.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4j.final/README.md) · **Size:** small
**Created:** 2026-10-15 13:36:24 EDT · **Closed:** 2026-10-15 23:23:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1kc][1] | Both update Agents-tab glossary strands; coordinate edits so the two glossary refreshes don't collide |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1kc/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `glossary/agent-clan.md`

The first sentence defines an agent clan as "a named, rootless container for agents that
run in parallel." That is inaccurate for most clans. Layering the declared intra-clan
`%wait` edges of every 2026 clan generation recorded on athena (1,241 generations,
10,188 member-turn `agent_meta.json` files) gives two or more dependency layers for
1,082 of them (87%):

- epic clans: 732 of 742;
- research swarms: 177 of 182;
- `toobig-` chains: 171 of 311.

Epic phases `%w` their blockers, and `.land` waits on every phase. A research swarm's
`.final` waits on the researchers, and `.linker` waits on `.final` and any media agents.

Proposed wording: "An agent clan is a named, rootless container for related agents,
which run in parallel unless `%wait` orders them into dependency layers." Keep the rest
of the strand.

If the clan-waves feature from the research report ships, also add a **Clan Wave**
term: a dependency layer of one clan generation's direct members, derived from declared
`%wait` edges, distinct from queue admission. Leave that addition to the
implementation.

## Notes

[2026-10-16T03:23:08Z · sase-1lc.land] Resolved by epic sase-1lc: sase/memory/glossary/agent-clan.md's first sentence now reads 'a named, rootless container for related agents whose members may run in parallel or in clan waves derived from their %wait edges' and links glossary:clan-wave (commits 8953f46b80, 7e1edb8d76), and a clan-wave strand was added. The clan-wave strand's keyword/heading defect found at landing is being fixed by sase-1lc's child landing epic.

## References

- research:202610/clan\_waves\_in\_agents\_tab/clan\_waves\_in\_agents\_tab\_\_final.md

## Lineage

```mermaid
flowchart TD
    n0["sase-1lb: Agent Clan glossary strand says members run in parallel; 87% of clans are %wait-layered [closed]"]
```
