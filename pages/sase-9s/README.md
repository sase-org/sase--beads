# Bead: sase-9s — Detached background tasks and a single epic-launch path

[Bead Pages](../README.md) / sase-9s

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-9s.land`
**Created:** 2026-07-26 07:20:14 EDT · **Closed:** 2026-07-26 13:37:35 EDT
**Plan:** [sase/repos/plans/202607/detached\_epic\_launch.md](https://github.com/sase-org/sase--plans/blob/main/sase/repos/plans/202607/detached_epic_launch.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/detached_epic_launch.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/detached_epic_launch.md

<!-- sase:links:end -->

## Description

Approving an epic plan always launches `sase bead work` as one durable, session-independent "detached" background task — from the TUI, from Telegram, from the CLI, or with nothing interactive running at all — and that task is legible, killable, and beautiful on every surface that shows background tasks.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-9s.1](sase-9s.1.md) | Break the agents\_sync to ace.tui import cycle | ✓ closed | small | 2026-07-26 | 1 | 1 |
| [sase-9s.2](sase-9s.2.md) | Accept the detached task kind in the Rust core | ✓ closed | small | 2026-07-26 | 1 | 1 |
| [sase-9s.3](sase-9s.3.md) | Resolve the epic launch workspace without provider env vars | ✓ closed | small | 2026-07-26 | 1 | 1 |
| [sase-9s.4](sase-9s.4.md) | Detached task submission, ownership, and filtering | ✓ closed | small | 2026-07-26 | 1 | 1 |
| [sase-9s.5](sase-9s.5.md) | Launch approved epics as one detached sase bead work task | ✓ closed | medium | 2026-07-26 | 1 | 1 |
| [sase-9s.6](sase-9s.6.md) | Collapse every epic approval onto the detached launch | ✓ closed | medium | 2026-07-26 | 1 | 1 |
| [sase-9s.7](sase-9s.7.md) | First-class detached tasks on the CLI and in the TUI | ✓ closed | medium | 2026-07-26 | 1 | 1 |
| [sase-9s.8](sase-9s.8.md) | End-to-end verification with and without a TUI | ✓ closed | small | 2026-07-26 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-9s: Detached background tasks and a single epic-launch path [closed]"]
    n1["sase-9s.1: Break the agents_sync to ace.tui import cycle [closed]"]
    n2["sase-9s.2: Accept the detached task kind in the Rust core [closed]"]
    n3["sase-9s.3: Resolve the epic launch workspace without provider env vars [closed]"]
    n4["sase-9s.4: Detached task submission, ownership, and filtering [closed]"]
    n5["sase-9s.5: Launch approved epics as one detached sase bead work task [closed]"]
    n6["sase-9s.6: Collapse every epic approval onto the detached launch [closed]"]
    n7["sase-9s.7: First-class detached tasks on the CLI and in the TUI [closed]"]
    n8["sase-9s.8: End-to-end verification with and without a TUI [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n2 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
    n4 -.-> n7
    n5 -.-> n6
    n6 -.-> n8
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-9s.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9s.1/README.md) | [sase-9s.1](sase-9s.1.md) | 1 |
| [bbugyi200.athena.sase-9s.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9s.2/README.md) | [sase-9s.2](sase-9s.2.md) | 1 |
| [bbugyi200.athena.sase-9s.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9s.3/README.md) | [sase-9s.3](sase-9s.3.md) | 1 |
| [bbugyi200.athena.sase-9s.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9s.4/README.md) | [sase-9s.4](sase-9s.4.md) | 1 |
| [bbugyi200.athena.sase-9s.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9s.5/README.md) | [sase-9s.5](sase-9s.5.md) | 1 |
| [bbugyi200.athena.sase-9s.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9s.6/README.md) | [sase-9s.6](sase-9s.6.md) | 1 |
| [bbugyi200.athena.sase-9s.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9s.7/README.md) | [sase-9s.7](sase-9s.7.md) | 1 |
| [bbugyi200.athena.sase-9s.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-9s.land.md) | [sase-9s](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@2584f63`](https://github.com/sase-org/sase-core/commit/2584f63019af33f7abcb5b064d47567d0c6c38fe) | feat(tasks): accept the detached task kind in the background task store (sase-9s.2) | [sase-9s.2](sase-9s.2.md) | 2026-07-26 07:45:39 EDT |
| sase | [`657f14f`](https://github.com/sase-org/sase/commit/657f14f778c6dcaf636f9b6ec2e8a73cefd1440c) | fix: resolve epic launch workspace from shared env contract (sase-9s.3) | [sase-9s.3](sase-9s.3.md) | 2026-07-26 08:06:36 EDT |
| sase | [`f49e598`](https://github.com/sase-org/sase/commit/f49e598037b7e1183e4434bc198cc39a4d72bbf4) | feat(tasks): submit, own, and filter detached tasks (sase-9s.4) | [sase-9s.4](sase-9s.4.md) | 2026-07-26 08:28:54 EDT |
| sase | [`a3b3ff7`](https://github.com/sase-org/sase/commit/a3b3ff7bf14b1fd6fb555c6c7c2703c152e5e4d9) | fix: break agents sync ace import cycle (sase-9s.1) | [sase-9s.1](sase-9s.1.md) | 2026-07-26 08:34:04 EDT |
| sase | [`6d78d49`](https://github.com/sase-org/sase/commit/6d78d490d27eec12e0b28f2f554a44dc60c46b5e) | feat(bead): launch approved epics as detached tasks (sase-9s.5) | [sase-9s.5](sase-9s.5.md) | 2026-07-26 08:59:14 EDT |
| sase | [`9176e23`](https://github.com/sase-org/sase/commit/9176e2396ef8e4516e38c0221c5b9513bc65647b) | feat(tasks): expose detached work across CLI and TUI (sase-9s.7) | [sase-9s.7](sase-9s.7.md) | 2026-07-26 09:00:08 EDT |
| sase | [`b6d59fa`](https://github.com/sase-org/sase/commit/b6d59fa0fa7824a21dbf393c2b689797dbaa2d73) | feat!: remove legacy epic approval launch paths (sase-9s.6) | [sase-9s.6](sase-9s.6.md) | 2026-07-26 09:44:39 EDT |
| sase | [`f499ca1`](https://github.com/sase-org/sase/commit/f499ca1db61a7f2ccef55e6d8d59f57048617d49) | feat(tasks): record detached epic launch origins (sase-9s) | [sase-9s](README.md) | 2026-07-26 13:40:57 EDT |
| sase | [`1cb134f`](https://github.com/sase-org/sase/commit/1cb134fd1cd8e76f8427aad797844a8c681060b8) | test: stabilize post-rebase suite checks (sase-9s) | [sase-9s](README.md) | 2026-07-26 14:43:57 EDT |
| sase--plans | [`sase--plans@0b47353`](https://github.com/sase-org/sase--plans/commit/0b473530b6a03c4719f45620a2dc1fa0059aa621) | docs: mark detached epic launch plan done (sase-9s) | [sase-9s](README.md) | 2026-07-26 14:49:23 EDT |
