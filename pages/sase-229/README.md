# Bead: sase-229 — Give Bob task beads their own Bob Task section on every surface

[Bead Pages](../README.md) / sase-229

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a0.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.a0.plan.md) · **Assignee:** `sase-229.land`
**Created:** 2026-12-21 15:41:19 EST
**Plan:** [202612/bob\_task\_section.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_section.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_task_section.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_section.md

<!-- sase:links:end -->

## Description

Every surface that shows a bob task bead leads with the Obsidian task as Bryan wrote it, agents receive the same text as inert quoted data, and the bead description holds only worker rules.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-229.1](sase-229.1.md) | Add section fields, field search and the mobile wire to sase-core | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-229.2](sase-229.2.md) | Render sections in the bead CLI, agent reads and swarm briefs | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-229.3](sase-229.3.md) | Lead the Agents BEAD lane with the task and fold the rules | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-229.4](sase-229.4.md) | Show sections in bead detail, modals, pages, gates and mobile | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-229.5](sase-229.5.md) | Parse bead sections safely in the Telegram bead command | ✓ closed | small | 2026-12-21 | 1 | 0 |
| [sase-229.6](sase-229.6.md) | Store the Obsidian task in its own field from sase-bob | ✓ closed | medium | 2026-12-21 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-229: Give Bob task beads their own Bob Task section on every surface [in_progress]"]
    n1["sase-229.1: Add section fields, field search and the mobile wire to sase-core [closed]"]
    n2["sase-229.2: Render sections in the bead CLI, agent reads and swarm briefs [closed]"]
    n3["sase-229.3: Lead the Agents BEAD lane with the task and fold the rules [closed]"]
    n4["sase-229.4: Show sections in bead detail, modals, pages, gates and mobile [closed]"]
    n5["sase-229.5: Parse bead sections safely in the Telegram bead command [closed]"]
    n6["sase-229.6: Store the Obsidian task in its own field from sase-bob [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n2 -.-> n6
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-229.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.1/README.md) | [sase-229.1](sase-229.1.md) | 1 |
| [bbugyi200.apollo.sase-229.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.2/README.md) | [sase-229.2](sase-229.2.md) | 1 |
| [bbugyi200.apollo.sase-229.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.3/README.md) | [sase-229.3](sase-229.3.md) | 1 |
| [bbugyi200.apollo.sase-229.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.4/README.md) | [sase-229.4](sase-229.4.md) | 1 |
| [bbugyi200.apollo.sase-229.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.5/README.md) | [sase-229.5](sase-229.5.md) | 0 |
| [bbugyi200.apollo.sase-229.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.6/README.md) | [sase-229.6](sase-229.6.md) | 1 |
| [bbugyi200.apollo.sase-229.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.land/README.md) | [sase-229](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@b654bc7`](https://github.com/sase-org/sase-core/commit/b654bc7b936e00e9b204e8586481803a472bbfa6) | feat: add task-type section role, quoted data, search, and mobile wire | [sase-229.1](sase-229.1.md) | 2026-12-21 17:31:08 EST |
| sase | [`40e4faf`](https://github.com/sase-org/sase/commit/40e4faf16f679fba47d5eef7aa7b0e99d735bd5c) | feat(beads): render task-type sections in CLI, reads, swarm and protection | [sase-229.2](sase-229.2.md) | 2026-12-21 18:44:03 EST |
| sase | [`928d010`](https://github.com/sase-org/sase/commit/928d0100e74b4540a2245581dc379f1d03a01a15) | feat(beads): show task-type sections in detail, modals, pages, gates and mobile | [sase-229.4](sase-229.4.md) | 2026-12-21 22:19:21 EST |
| sase | [`d61dfaa`](https://github.com/sase-org/sase/commit/d61dfaa04a02987e22a40e16ab1f600e0e79ffa3) | feat(ace): lead the Agents BEAD lane with task-type sections | [sase-229.3](sase-229.3.md) | 2026-12-21 23:24:50 EST |
| sase-bob | [`sase-bob@8241452`](https://github.com/bobs-org/sase-bob/commit/82414522a83cd3dde803c149efb0446ee3281477) | feat(dispatch): store the Bob task and redo feedback in their own bead fields | [sase-229.6](sase-229.6.md) | 2026-12-22 00:38:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-229.3][1] | Epic context and sibling status | 1 |
| read-by | [agent:sase-229.5][2] | need example CHILDREN with PHASES rendering for telegram parser | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.5/README.md

<!-- sase:referenced-by:end -->
