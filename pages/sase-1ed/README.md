# Bead: sase-1ed — sase\_memory\_read skill should point agents at sase memory history -f json for past versions

[Bead Pages](../README.md) / sase-1ed

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1dr.land` · **Size:** small
**Created:** 2026-10-01 15:28:44 EDT

## Description

\## Memory update

- **Path:** `src/sase/xprompts/skills/sase_memory_read.md`

Add a short section to the sase_memory_read skill source: when an agent needs how a memory note, web, strand, or AGENTS.md changed (past versions, diffs, the cross-file changes feed), use 'sase memory history <selector> -f json' (plus -A REV, -d, -l N). Note that viewing history never records an audited read, so it complements rather than replaces 'sase memory read'. Regenerate and redeploy the generated skills per the generated_skills memory note.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ed: sase_memory_read skill should point agents at sase memory history -f json for past versions [ready]"]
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
