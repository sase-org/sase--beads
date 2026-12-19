# Bead: sase-21g — Update Obsidian agent status reliably when plans are approved or answered

[Bead Pages](../README.md) / sase-21g

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1om--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1om.md) · **Assignee:** `sase-21g.land`
**Created:** 2026-12-19 10:11:00 EST
**Plan:** [202612/fix\_needs\_review\_after\_plan\_approval.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_needs_review_after_plan_approval.md)

## Description

On the first harvest with reliable evidence, retire the answered plan's reason and notification ID. Show current work, a new human decision or a terminal result.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-21g.1](sase-21g.1.md) | Classify settled gate turns and monitor turns accurately in host completion | ◐ in_progress | medium | 2026-12-19 | 0 | 0 |
| [sase-21g.2](sase-21g.2.md) | Pin the core revision and expose pending\_gate\_kind in SASE host\_completion | ◐ in_progress | medium | 2026-12-19 | 0 | 0 |
| [sase-21g.3](sase-21g.3.md) | Clear Needs you after plan approval across all plan, epic, and direct flows in sase-bob | ◐ in_progress | medium | 2026-12-19 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-21g: Update Obsidian agent status reliably when plans are approved or answered [in_progress]"]
    n1["sase-21g.1: Classify settled gate turns and monitor turns accurately in host completion [in_progress]"]
    n2["sase-21g.2: Pin the core revision and expose pending_gate_kind in SASE host_completion [in_progress]"]
    n3["sase-21g.3: Clear Needs you after plan approval across all plan, epic, and direct flows in sase-bob [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```
