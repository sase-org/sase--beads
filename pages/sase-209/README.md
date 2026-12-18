# Bead: sase-209 — Suppress stranded-bead notifications during ,x kill-and-edit

[Bead Pages](../README.md) / sase-209

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1od](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1od.md) · **Assignee:** `sase-209.land`
**Created:** 2026-12-18 11:28:17 EST
**Plan:** [202612/suppress\_stranded\_on\_kill\_and\_edit.md](https://github.com/sase-org/sase--plans/blob/main/202612/suppress_stranded_on_kill_and_edit.md)

## Description

Bead-linked agents killed and relaunched with ,x (and ,X) never trigger false-positive stranded-bead notifications, ACE toasts, escalation launches, or zombie .land relaunches while the user edits and submits the replacement, and genuinely abandoned or failed relaunches still surface truthfully.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-209.1](sase-209.1.md) | Add relaunch\_in\_flight ownership to sase-core | ✓ closed | small | 2026-12-18 | 1 | 1 |
| [sase-209.2](sase-209.2.md) | Durable relaunch hold store, collectors, and cache invalidation | ◐ in_progress | medium | 2026-12-18 | 1 | 0 |
| [sase-209.3](sase-209.3.md) | Wire TUI relaunch hold lifecycle and update docs | ◐ in_progress | medium | 2026-12-18 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-209: Suppress stranded-bead notifications during ,x kill-and-edit [in_progress]"]
    n1["sase-209.1: Add relaunch_in_flight ownership to sase-core [closed]"]
    n2["sase-209.2: Durable relaunch hold store, collectors, and cache invalidation [in_progress]"]
    n3["sase-209.3: Wire TUI relaunch hold lifecycle and update docs [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-209.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-209.1/README.md) | [sase-209.1](sase-209.1.md) | 1 |
| [bbugyi200.athena.sase-209.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-209.2/README.md) | [sase-209.2](sase-209.2.md) | 0 |
| [bbugyi200.athena.sase-209.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-209.3/README.md) | [sase-209.3](sase-209.3.md) | 0 |
| [bbugyi200.athena.sase-209.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-209.land/README.md) | [sase-209](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@941b430`](https://github.com/sase-org/sase-core/commit/941b4303bfc8be9024dc718bb85fd62d9da17192) | feat(core): add relaunch\_in\_flight ownership to stranded-work and zombie-plan evaluators | [sase-209.1](sase-209.1.md) | 2026-12-18 12:03:36 EST |
