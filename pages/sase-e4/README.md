# Bead: sase-e4 — Stop TUI freezes caused by workspace materialization on the render path

[Bead Pages](../README.md) / sase-e4

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.rr](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.rr/README.md) · **Assignee:** `sase-e4.land`
**Created:** 2026-08-02 09:05:45 EDT · **Closed:** 2026-08-02 09:40:56 EDT
**Plan:** [202608/tui\_freeze\_render\_path\_git.md](https://github.com/sase-org/sase--plans/blob/main/202608/tui_freeze_render_path_git.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/tui_freeze_render_path_git.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/tui_freeze_render_path_git.md

<!-- sase:links:end -->

## Description

Navigating and viewing agents in the ACE TUI never blocks the UI thread on git clone/fetch/push, SDD store locks, or registry writes; multi-second random freezes stop, and any freeze that does occur is captured by the stall watchdog.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-e4.1](sase-e4.1.md) | Read-only workspace directory probe API | ✓ closed | medium | 2026-08-02 | 0 | 0 |
| [sase-e4.2](sase-e4.2.md) | Convert agent-detail hint rendering to the probe API | ✓ closed | medium | 2026-08-02 | 1 | 0 |
| [sase-e4.3](sase-e4.3.md) | Audit remaining TUI resolution call sites | ✓ closed | medium | 2026-08-02 | 1 | 0 |
| [sase-e4.4](sase-e4.4.md) | Regression guard against materialization on the UI thread | ✓ closed | small | 2026-08-02 | 1 | 0 |
| [sase-e4.5](sase-e4.5.md) | Close the stall-watchdog forensics gap | ✓ closed | small | 2026-08-02 | 0 | 0 |
| [sase-e4.6](sase-e4.6.md) | Reduce agents-tab reload cost | ✓ closed | large | 2026-08-02 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-e4: Stop TUI freezes caused by workspace materialization on the render path [closed]"]
    n1["sase-e4.1: Read-only workspace directory probe API [closed]"]
    n2["sase-e4.2: Convert agent-detail hint rendering to the probe API [closed]"]
    n3["sase-e4.3: Audit remaining TUI resolution call sites [closed]"]
    n4["sase-e4.4: Regression guard against materialization on the UI thread [closed]"]
    n5["sase-e4.5: Close the stall-watchdog forensics gap [closed]"]
    n6["sase-e4.6: Reduce agents-tab reload cost [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-e4.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e4.2/README.md) | [sase-e4.2](sase-e4.2.md) | 0 |
| [bbugyi200.athena.sase-e4.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e4.3/README.md) | [sase-e4.3](sase-e4.3.md) | 0 |
| [bbugyi200.athena.sase-e4.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e4.4/README.md) | [sase-e4.4](sase-e4.4.md) | 0 |
| [bbugyi200.athena.sase-e4.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-e4.6.md) | [sase-e4.6](sase-e4.6.md) | 0 |
| [bbugyi200.athena.sase-e4.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e4.land/README.md) | [sase-e4](README.md) | 0 |
