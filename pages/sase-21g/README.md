# Bead: sase-21g — Update Obsidian agent status reliably when plans are approved or answered

[Bead Pages](../README.md) / sase-21g

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1om--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1om.md) · **Assignee:** `sase-21g.land`
**Created:** 2026-12-19 10:11:00 EST
**Plan:** [202612/fix\_needs\_review\_after\_plan\_approval.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_needs_review_after_plan_approval.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/fix_needs_review_after_plan_approval.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/fix_needs_review_after_plan_approval.md

<!-- sase:links:end -->

## Description

On the first harvest with reliable evidence, retire the answered plan's reason and notification ID. Show current work, a new human decision or a terminal result.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-21g.1](sase-21g.1.md) | Classify settled gate turns and monitor turns accurately in host completion | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [sase-21g.2](sase-21g.2.md) | Pin the core revision and expose pending\_gate\_kind in SASE host\_completion | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [sase-21g.3](sase-21g.3.md) | Clear Needs you after plan approval across all plan, epic, and direct flows in sase-bob | ◐ in_progress | medium | 2026-12-19 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-21g: Update Obsidian agent status reliably when plans are approved or answered [in_progress]"]
    n1["sase-21g.1: Classify settled gate turns and monitor turns accurately in host completion [closed]"]
    n2["sase-21g.2: Pin the core revision and expose pending_gate_kind in SASE host_completion [closed]"]
    n3["sase-21g.3: Clear Needs you after plan approval across all plan, epic, and direct flows in sase-bob [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21g.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.1/README.md) | [sase-21g.1](sase-21g.1.md) | 1 |
| [bbugyi200.athena.sase-21g.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21g.2.md) | [sase-21g.2](sase-21g.2.md) | 1 |
| [bbugyi200.athena.sase-21g.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21g.3.md) | [sase-21g.3](sase-21g.3.md) | 1 |
| [bbugyi200.athena.sase-21g.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.land/README.md) | [sase-21g](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@98356c9`](https://github.com/sase-org/sase-core/commit/98356c9e8d25db7555d817db69245603ea81b74a) | feat(agent-scan): classify host completion with pending gate kind | [sase-21g.1](sase-21g.1.md) | 2026-12-19 11:08:10 EST |
| sase | [`8d1bda4`](https://github.com/sase-org/sase/commit/8d1bda49e12a843149e17192c83fe8dd0232f3fd) | feat(host-completion): pin core and expose pending\_gate\_kind | [sase-21g.2](sase-21g.2.md) | 2026-12-19 12:27:45 EST |
| sase-bob | [`sase-bob@e58116d`](https://github.com/bobs-org/sase-bob/commit/e58116db5d075940f874ae26090ef4e0694319a8) | fix(dispatch): clear approval waits after plan handoff | [sase-21g.3](sase-21g.3.md) | 2026-12-19 13:22:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21g.1][1] | epic scope | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.1/README.md

<!-- sase:referenced-by:end -->
