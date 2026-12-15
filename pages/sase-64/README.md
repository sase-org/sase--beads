# Bead: sase-64 — Host-owned epic launch via sase bead work \<plan\_file\>

[Bead Pages](../README.md) / sase-64

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-15 10:30:33 EDT · **Closed:** 2026-07-15 12:30:01 EDT
**Plan:** [202607/bead\_work\_from\_plan\_file.md](https://github.com/sase-org/sase--plans/blob/main/202607/bead_work_from_plan_file.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/bead_work_from_plan_file.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/bead_work_from_plan_file.md

<!-- sase:links:end -->

## Description

Approving an epic plan no longer runs bead creation and agent launch inside the dying planner agent. `sase bead work` accepts an epic plan file, creates the epic and phase beads with their dependencies, and launches the epic with excellent CLI output; approval surfaces run that command host-side (a visible background task in the TUI), and the planner agent finishes cleanly instead of crashing.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-64.1](sase-64.1.md) | sase bead work \<plan\_file\> creates beads and launches from a plan file | ✓ closed | small | 2026-07-15 | 1 | 1 |
| [sase-64.2](sase-64.2.md) | Crash-proof epic approval in the agent exec loop | ✓ closed | small | 2026-07-15 | 1 | 1 |
| [sase-64.3](sase-64.3.md) | Host-owned epic launch from TUI, CLI, and headless approvals | ✓ closed | small | 2026-07-15 | 1 | 1 |
| [sase-64.4](sase-64.4.md) | Documentation and end-to-end verification | ✓ closed | small | 2026-07-15 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-64: Host-owned epic launch via sase bead work &lt;plan_file&gt; [closed]"]
    n1["sase-64.1: sase bead work &lt;plan_file&gt; creates beads and launches from a plan file [closed]"]
    n2["sase-64.2: Crash-proof epic approval in the agent exec loop [closed]"]
    n3["sase-64.3: Host-owned epic launch from TUI, CLI, and headless approvals [closed]"]
    n4["sase-64.4: Documentation and end-to-end verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-64.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-64.1/README.md) | [sase-64.1](sase-64.1.md) | 1 |
| [bbugyi200.athena.sase-64.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-64.2/README.md) | [sase-64.2](sase-64.2.md) | 1 |
| [bbugyi200.athena.sase-64.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-64.3/README.md) | [sase-64.3](sase-64.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a6c5c69`](https://github.com/sase-org/sase/commit/a6c5c69a649387b820fbdb52c02478c6ea05aaf6) | feat(cli): launch epic work from plan files (sase-64.1) | [sase-64.1](sase-64.1.md) | 2026-07-15 11:05:12 EDT |
| sase | [`3c0b0ea`](https://github.com/sase-org/sase/commit/3c0b0ea24a1085a7d719f37d644f663b1e0c469e) | feat: harden epic approval handoff (sase-64.2) | [sase-64.2](sase-64.2.md) | 2026-07-15 11:34:21 EDT |
| sase | [`33d30ba`](https://github.com/sase-org/sase/commit/33d30ba0f4ce450bb7e56e22228dcf6b246883e2) | feat: make epic approval launches host-owned (sase-64.3) | [sase-64.3](sase-64.3.md) | 2026-07-15 12:00:23 EDT |
