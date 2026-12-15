# Bead: sase-17o — Project artifact links from agents to the beads they wait on

[Bead Pages](../README.md) / sase-17o

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0qk](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0qk.md) · **Assignee:** `sase-17o.land`
**Created:** 2026-09-24 08:23:07 EDT · **Closed:** 2026-09-24 10:30:41 EDT
**Plan:** [202609/agent\_wait\_bead\_links.md](https://github.com/sase-org/sase--plans/blob/main/202609/agent_wait_bead_links.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/agent_wait_bead_links.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-17s][2] | Epic that added the bead-only awaits relation this task extends to agent targets |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/agent_wait_bead_links.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17s/README.md

<!-- sase:links:end -->

## Description

An agent launched with `%wait(bead=<id>)` gets a durable, visible artifact link to that bead, just as `%id(..., bead=<id>)` already yields `agent:<name> implements bead:<id>`.

## Notes

[2026-09-24T14:30:41Z · sase-17o.land] VERIFIED: sase-17o.1 — sase-core eef7ca4 (on origin/master, no later drift) adds projection-only awaits/awaited-by builtin with Rust tests. sase-17o.2 — 8d97ef766 pins eef7ca4, publishes normalized wait_for_beads (live + dismissed waiting_for_beads fallback) via V2_METADATA_FIELDS/portable_metadata, adds agent-wait-bead projection rule wired into project_link_rows, Python _PROJECTION_RELATIONS + stale-binding lookup/label fallbacks, link-rail 'wait' sigil, docs (artifact_links.md, xprompt.md), regenerated relation registry/memory, and tests. LAND WORK: the plan asked to factor the shared scan/cache loop instead of copying it; the phase copied _agent_bead.py nearly verbatim, so land extracted src/sase/artifact_links/projection/_agent_meta_scan.py (project_agent_meta_rows) and slimmed both rules to per-metadata row builders (rule ids/cache keys unchanged); 76 artifact_links/wait/fallback tests pass. INTEGRATION: post-start commits 075225d53, 71fff39d1, 7d2272588 are ACE deck work with no relation/link/metadata overlap; nothing to integrate. VERIFICATION: just check passes fmt/ruff/mypy/flags/pyscripts/waits/changelog/terminology, fails at pre-existing symvision (private-import backlog, none in epic files); toobig and sase validate pass; test-scoped escalated to full: 52 failures identical with/without land diff, all agent_family AgentMetaWire wire errors from in-flight sase-17m (DISCOVERED ISSUE noted on sase-17m). Live E2E not possible yet: no published meta.json carries wait_for_beads (historical waits not backfilled, per plan). FOLLOW-UPS (sase-17o.2): #1 agent-to-agent waits -> new task sase-17s; #2 drop stale-binding fallbacks after floor raise -> new task sase-17t (fallbacks needed until a sase-core release contains eef7ca4); #3 orphaned prompt-archive objects in agents sidecar -> reproduced, new bug sase-17u (related sase-fi); #4 symvision red on clean HEAD -> duplicate, +1 on sase-17l, sase-17j, sase-17c. No --epic-symbol entries.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-17o.1](sase-17o.1.md) | Awaits relation in the sase-core registry | ✓ closed | small | 2026-09-24 | 1 | 1 |
| [sase-17o.2](sase-17o.2.md) | Publish bead waits and project awaits links | ✓ closed | medium | 2026-09-24 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-17o: Project artifact links from agents to the beads they wait on [closed]"]
    n1["sase-17o.1: Awaits relation in the sase-core registry [closed]"]
    n2["sase-17o.2: Publish bead waits and project awaits links [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-17o.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17o.1/README.md) | [sase-17o.1](sase-17o.1.md) | 1 |
| [bbugyi200.athena.sase-17o.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17o.2/README.md) | [sase-17o.2](sase-17o.2.md) | 1 |
| [bbugyi200.athena.sase-17o.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17o.land/README.md) | [sase-17o](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@eef7ca4`](https://github.com/sase-org/sase-core/commit/eef7ca415c763e8ba7c7b3040b50cee5d08c7539) | feat(artifact-links): add projection-only awaits/awaited-by relation | [sase-17o.1](sase-17o.1.md) | 2026-09-24 08:33:38 EDT |
| sase | [`8d97ef7`](https://github.com/sase-org/sase/commit/8d97ef7661de6b7aa42cf979d166606c7ee1d815) | feat(wait-links): publish wait\_for\_beads and project agent awaits bead links (sase-17o.2) | [sase-17o.2](sase-17o.2.md) | 2026-09-24 09:16:17 EDT |
| sase | [`b67903f`](https://github.com/sase-org/sase/commit/b67903f52879d093e2dadbef186ccecbe7176217) | refactor(artifact-links): share the agent meta.json scan/cache loop between projection rules (sase-17o) | [sase-17o](README.md) | 2026-09-24 10:38:35 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2i.cdx][1] | Assess E1 named-tools and ToolRun ledger outcomes before refining E3 and E4 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2i.cdx/README.md

<!-- sase:referenced-by:end -->
