# Bead: sase-23l — Talk to a running agent through its bead

[Bead Pages](../README.md) / sase-23l

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.land`
**Created:** 2026-12-22 19:12:39 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

## Description

When someone changes a bead, the agent working on it finds out at its next sase command, must read the change before it can finish, and can have its running monitor stopped on request so it starts again with the note.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-23l.1](sase-23l.1.md) | Record who made each change and work out what is unread | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [sase-23l.10](sase-23l.10.md) | Interrupt from the Add note dialog | ◐ in_progress | small | 2026-12-22 | 0 | 0 |
| [sase-23l.11](sase-23l.11.md) | Prove the whole flow and document it | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [sase-23l.2](sase-23l.2.md) | Store what each agent session has seen | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [sase-23l.3](sase-23l.3.md) | Track changes and reads in every bead command | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [sase-23l.4](sase-23l.4.md) | Remind the agent at its next sase command | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [sase-23l.5](sase-23l.5.md) | Refuse to finish while changes are unread | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [sase-23l.6](sase-23l.6.md) | Tell the author whether the change was seen | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [sase-23l.7](sase-23l.7.md) | Give an agent one retry, then log or fail the run | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |
| [sase-23l.8](sase-23l.8.md) | Remind Claude agents after any tool call | ◐ in_progress | small | 2026-12-22 | 0 | 0 |
| [sase-23l.9](sase-23l.9.md) | Stop a monitor and restart its agent with the note | ◐ in_progress | medium | 2026-12-22 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-23l: Talk to a running agent through its bead [in_progress]"]
    n1["sase-23l.1: Record who made each change and work out what is unread [in_progress]"]
    n2["sase-23l.10: Interrupt from the Add note dialog [in_progress]"]
    n3["sase-23l.11: Prove the whole flow and document it [in_progress]"]
    n4["sase-23l.2: Store what each agent session has seen [in_progress]"]
    n5["sase-23l.3: Track changes and reads in every bead command [in_progress]"]
    n6["sase-23l.4: Remind the agent at its next sase command [in_progress]"]
    n7["sase-23l.5: Refuse to finish while changes are unread [in_progress]"]
    n8["sase-23l.6: Tell the author whether the change was seen [in_progress]"]
    n9["sase-23l.7: Give an agent one retry, then log or fail the run [in_progress]"]
    n10["sase-23l.8: Remind Claude agents after any tool call [in_progress]"]
    n11["sase-23l.9: Stop a monitor and restart its agent with the note [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n1 -.-> n5
    n2 -.-> n3
    n4 -.-> n5
    n5 -.-> n6
    n5 -.-> n7
    n6 -.-> n8
    n6 -.-> n10
    n6 -.-> n11
    n7 -.-> n9
    n8 -.-> n2
    n9 -.-> n11
    n10 -.-> n3
    n11 -.-> n2
```
