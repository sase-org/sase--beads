# Bead: sase-y1 — Keep machine artifact-link mutations out of primary sidecar clones

[Bead Pages](../README.md) / sase-y1

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.04n](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.04n.md) · **Assignee:** `sase-y0.land`
**Created:** 2026-09-07 14:56:11 EDT · **Closed:** 2026-09-07 15:13:21 EDT
**Plan:** [202609/machine\_link\_mutations\_off\_primary.md](https://github.com/sase-org/sase--plans/blob/main/202609/machine_link_mutations_off_primary.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/machine_link_mutations_off_primary.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/machine_link_mutations_off_primary.md

<!-- sase:links:end -->

## Description

SASE background link maintenance never dirties or commits into the sidecar clones nested under a project's primary (human) workspace checkout: rename-repair deletions are committable, every background writer authorizes before mutating with an honest machine origin, machine writes land in hidden host-owned sidecar clones that push to the remote, the primary's clones converge via pull-based auto-sync only, and the currently stranded deletions are healed with a doctor guardrail against recurrence.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-y1.1](sase-y1.1.md) | Make removed link indexes committable | ✓ closed | small | 2026-09-07 | 0 | 0 |
| [sase-y1.2](sase-y1.2.md) | Authorize before mutating, with honest machine origin | ✓ closed | medium | 2026-09-07 | 1 | 0 |
| [sase-y1.3](sase-y1.3.md) | Machine writes move to hidden host-owned sidecar clones | ✓ closed | large | 2026-09-07 | 1 | 0 |
| [sase-y1.4](sase-y1.4.md) | Heal stranded deletions and add a doctor guardrail | ✓ closed | small | 2026-09-07 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-y1: Keep machine artifact-link mutations out of primary sidecar clones [closed]"]
    n1["sase-y1.1: Make removed link indexes committable [closed]"]
    n2["sase-y1.2: Authorize before mutating, with honest machine origin [closed]"]
    n3["sase-y1.3: Machine writes move to hidden host-owned sidecar clones [closed]"]
    n4["sase-y1.4: Heal stranded deletions and add a doctor guardrail [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-y1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-y1.2/README.md) | [sase-y1.2](sase-y1.2.md) | 0 |
| [bbugyi200.athena.sase-y1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-y1.3/README.md) | [sase-y1.3](sase-y1.3.md) | 0 |
| [bbugyi200.athena.sase-y1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-y1.land/README.md) | [sase-y1](README.md) | 0 |
