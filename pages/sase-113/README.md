# Bead: sase-113 — Rename the public AXE and ACE interfaces to Schedule and TUI

[Bead Pages](../README.md) / sase-113

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0kz](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0kz.md) · **Assignee:** `sase-113.land`
**Created:** 2026-09-14 15:33:51 EDT · **Closed:** 2026-09-15 10:20:20 EDT
**Plan:** [202609/schedule\_tui\_interfaces.md](https://github.com/sase-org/sase--plans/blob/main/202609/schedule_tui_interfaces.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/schedule_tui_interfaces.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/schedule_tui_interfaces.md

<!-- sase:links:end -->

## Description

Make schedule, routine, job, and tui the consistent public interfaces across SASE while preserving scheduler behavior and existing internal identities.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-113.1](sase-113.1.md) | Canonical commands and compatibility contract | ✓ closed | medium | 2026-09-14 | 0 | 0 |
| [sase-113.2](sase-113.2.md) | Shared configuration name translation | ✓ closed | medium | 2026-09-14 | 1 | 0 |
| [sase-113.3](sase-113.3.md) | Canonical configuration and migration interface | ✓ closed | medium | 2026-09-14 | 1 | 0 |
| [sase-113.4](sase-113.4.md) | Public job script and SDK interfaces | ✓ closed | medium | 2026-09-14 | 1 | 0 |
| [sase-113.5](sase-113.5.md) | Public status, references, and diagnostics | ✓ closed | medium | 2026-09-14 | 1 | 0 |
| [sase-113.6](sase-113.6.md) | Schedule tab and TUI terminology | ✓ closed | medium | 2026-09-14 | 1 | 0 |
| [sase-113.7](sase-113.7.md) | Plugin and operator-facing integrations | ✓ closed | medium | 2026-09-14 | 1 | 0 |
| [sase-113.8](sase-113.8.md) | Documentation, memory, skills, and current demos | ✓ closed | medium | 2026-09-14 | 1 | 0 |
| [sase-113.9](sase-113.9.md) | Combined acceptance and rollout verification | ✓ closed | medium | 2026-09-14 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-113: Rename the public AXE and ACE interfaces to Schedule and TUI [closed]"]
    n1["sase-113.1: Canonical commands and compatibility contract [closed]"]
    n2["sase-113.2: Shared configuration name translation [closed]"]
    n3["sase-113.3: Canonical configuration and migration interface [closed]"]
    n4["sase-113.4: Public job script and SDK interfaces [closed]"]
    n5["sase-113.5: Public status, references, and diagnostics [closed]"]
    n6["sase-113.6: Schedule tab and TUI terminology [closed]"]
    n7["sase-113.7: Plugin and operator-facing integrations [closed]"]
    n8["sase-113.8: Documentation, memory, skills, and current demos [closed]"]
    n9["sase-113.9: Combined acceptance and rollout verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n1 -.-> n2
    n1 -.-> n7
    n1 -.-> n9
    n2 -.-> n3
    n2 -.-> n9
    n3 -.-> n4
    n3 -.-> n6
    n3 -.-> n7
    n3 -.-> n9
    n4 -.-> n5
    n4 -.-> n7
    n4 -.-> n9
    n5 -.-> n6
    n5 -.-> n7
    n5 -.-> n9
    n6 -.-> n7
    n6 -.-> n9
    n7 -.-> n8
    n7 -.-> n9
    n8 -.-> n9
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-113.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-113.2/README.md) | [sase-113.2](sase-113.2.md) | 0 |
| [bbugyi200.athena.sase-113.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-113.3/README.md) | [sase-113.3](sase-113.3.md) | 0 |
| [bbugyi200.athena.sase-113.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-113.4/README.md) | [sase-113.4](sase-113.4.md) | 0 |
| [bbugyi200.athena.sase-113.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-113.5/README.md) | [sase-113.5](sase-113.5.md) | 0 |
| [bbugyi200.athena.sase-113.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-113.6/README.md) | [sase-113.6](sase-113.6.md) | 0 |
| [bbugyi200.athena.sase-113.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-113.7/README.md) | [sase-113.7](sase-113.7.md) | 0 |
| [bbugyi200.athena.sase-113.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-113.8/README.md) | [sase-113.8](sase-113.8.md) | 0 |
| [bbugyi200.athena.sase-113.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-113.9/README.md) | [sase-113.9](sase-113.9.md) | 0 |
| [bbugyi200.athena.sase-113.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-113.land/README.md) | [sase-113](README.md) | 0 |
