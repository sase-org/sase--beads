# Bead: sase-1e5 — Memory as seen by agent: open AGENTS.md at an agent's launch snapshot and link memory log rows to the exact version read

[Bead Pages](../README.md) / sase-1e5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1dr.land` · **Size:** large
**Created:** 2026-10-01 15:26:35 EDT

## Description

\## Feature proposal

Add an Agents-tab link that opens AGENTS.md in the memory history pager at the agent's launch snapshot (workspace HEAD and instruction blob OIDs recorded at launch by sase-1dr.1 in src/sase/axe/launch_evidence.py). Also make sase memory log rows link to the exact version read, using the blob_oid now stored on audited read events.

Listed in plan:202609/memory_history.md section 18 (Non-goals and follow-ups) and recorded by launch phase sase-1dr.12 as a PROPOSED FOLLOW-UP; the memory-history epic sase-1dr deliberately shipped without it, and its land agent triaged it here. (note #1)

## Notes

[2026-10-03T09:48:45Z · sase-1ev.land] Partly implemented by epic sase-1ev (agents-bridge, sase-1ev.10): sase-core blob:OID version selector (sase-core ba63f9df), AceMemoryHistory.version_for_blob, Agents-tab MEMORY lane version chips (≡ now / vK ⟲ N newer / ◌ uncommitted at read / batch aggregate), the 'AGENTS.md as launched' row from launch evidence (incl. not-in-git snapshot), and version-pinned v hints. REMAINING scope for this task: make 'sase memory log' rows link to / name the exact version read (the CLI half). Recorded by the sase-1ev land agent; consider resizing smaller at triage.

## Lineage

```mermaid
flowchart TD
    n0["sase-1e5: Memory as seen by agent: open AGENTS.md at an agent's launch snapshot and link memory log rows to the exact version read [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3c.cdx][1] | Check the previously filed memory history follow-up boundaries to avoid recommending duplicate scope as new work | 1 |
| read-by | [agent:research.3c.cld][2] | Research for TUI memory history design: follow-up context | 1 |
| read-by | [agent:research.3c.final][3] | Scope of follow-up to fold into memory history TUI design | 2 |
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
