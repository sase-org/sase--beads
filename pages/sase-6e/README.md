# Bead: sase-6e — Unified command-backed notification gates

[Bead Pages](../README.md) / sase-6e

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-16 15:05:20 EDT · **Closed:** 2026-07-16 20:12:23 EDT
**Plan:** [202607/unified\_notification\_gates.md](https://github.com/sase-org/sase--plans/blob/main/202607/unified_notification_gates.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/unified_notification_gates.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/unified_notification_gates.md

<!-- sase:links:end -->

## Description

Plan, epic-plan, question, and launch approvals use one durable, trusted request-envelope constructor behind sase notify create, with command-backed responses, shared waiting, typed transport projections, and no custom lifecycle-role subsystem.

## Notes

[2026-07-17T00:26:49Z · bryanbugyi34@gmail.com] COMMIT: c70b065

[2026-07-30T21:59:54Z · bryanbugyi34@gmail.com] [2026-07-17T00:25:10Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: da9075534

[2026-07-30T21:59:58Z · bryanbugyi34@gmail.com] [2026-07-17T00:26:06Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: f6e09fe

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-6e.1](sase-6e.1.md) | Remove custom lifecycle roles and plan member selection | ✓ closed | small | 2026-07-16 | 1 | 2 |
| [sase-6e.2](sase-6e.2.md) | Add typed EpicApproval core projection and gate fixes | ✓ closed | small | 2026-07-16 | 1 | 1 |
| [sase-6e.3](sase-6e.3.md) | Build the durable gate service and notify create API | ✓ closed | small | 2026-07-16 | 1 | 1 |
| [sase-6e.4](sase-6e.4.md) | Migrate launch approval and close its response loop | ✓ closed | small | 2026-07-16 | 1 | 1 |
| [sase-6e.5](sase-6e.5.md) | Generalize questions into command input gates | ✓ closed | small | 2026-07-16 | 1 | 1 |
| [sase-6e.6](sase-6e.6.md) | Migrate tale and epic plan approvals | ✓ closed | small | 2026-07-16 | 1 | 1 |
| [sase-6e.7](sase-6e.7.md) | Complete compatibility, documentation, and end-to-end verification | ✓ closed | small | 2026-07-16 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-6e: Unified command-backed notification gates [closed]"]
    n1["sase-6e.1: Remove custom lifecycle roles and plan member selection [closed]"]
    n2["sase-6e.2: Add typed EpicApproval core projection and gate fixes [closed]"]
    n3["sase-6e.3: Build the durable gate service and notify create API [closed]"]
    n4["sase-6e.4: Migrate launch approval and close its response loop [closed]"]
    n5["sase-6e.5: Generalize questions into command input gates [closed]"]
    n6["sase-6e.6: Migrate tale and epic plan approvals [closed]"]
    n7["sase-6e.7: Complete compatibility, documentation, and end-to-end verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6e](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-6e.md) | [sase-6e](README.md) | 3 |
| [bbugyi200.athena.sase-6e.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6e.1/README.md) | [sase-6e.1](sase-6e.1.md) | 2 |
| [bbugyi200.athena.sase-6e.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6e.2/README.md) | [sase-6e.2](sase-6e.2.md) | 1 |
| [bbugyi200.athena.sase-6e.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6e.3/README.md) | [sase-6e.3](sase-6e.3.md) | 1 |
| [bbugyi200.athena.sase-6e.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6e.4/README.md) | [sase-6e.4](sase-6e.4.md) | 1 |
| [bbugyi200.athena.sase-6e.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6e.5/README.md) | [sase-6e.5](sase-6e.5.md) | 1 |
| [bbugyi200.athena.sase-6e.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6e.6/README.md) | [sase-6e.6](sase-6e.6.md) | 1 |
| [bbugyi200.athena.sase-6e.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6e.7/README.md) | [sase-6e.7](sase-6e.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@00c95de`](https://github.com/sase-org/sase-core/commit/00c95de655e474e4ab8eb4bb2e96a721bb9e73c9) | feat(agent-scan)!: drop custom role metadata (sase-6e.1) | [sase-6e.1](sase-6e.1.md) | 2026-07-16 15:50:32 EDT |
| sase | [`023aadf`](https://github.com/sase-org/sase/commit/023aadf1d11595e98c11387f7e0990e575f4ce57) | feat(agent-family)!: remove custom lifecycle roles (sase-6e.1) | [sase-6e.1](sase-6e.1.md) | 2026-07-16 15:57:40 EDT |
| sase-core | [`sase-core@42da977`](https://github.com/sase-org/sase-core/commit/42da97773ba4faf0c5e29182239c679ae56456fb) | feat(notifications): add typed epic approval projection (sase-6e.2) | [sase-6e.2](sase-6e.2.md) | 2026-07-16 16:21:29 EDT |
| sase | [`7294db9`](https://github.com/sase-org/sase/commit/7294db9bb5c60ab2935ee059e4af528026b7323d) | feat(notifications): add durable command-backed gates (sase-6e.3) | [sase-6e.3](sase-6e.3.md) | 2026-07-16 16:56:01 EDT |
| sase | [`5c8cd12`](https://github.com/sase-org/sase/commit/5c8cd1276b472ccd65cbcfadd3dcf7ff6d3eacbe) | feat(notifications): migrate launch approvals to durable gates (sase-6e.4) | [sase-6e.4](sase-6e.4.md) | 2026-07-16 17:30:54 EDT |
| sase | [`3b0c4ad`](https://github.com/sase-org/sase/commit/3b0c4adc6fb2a1ee139e5dc91825e86390111038) | feat: generalize user questions into command gates (sase-6e.5) | [sase-6e.5](sase-6e.5.md) | 2026-07-16 18:16:59 EDT |
| sase | [`763bf73`](https://github.com/sase-org/sase/commit/763bf73edceb0d0604058f48848fe7484107c650) | feat: migrate plan approvals to notification gates (sase-6e.6) | [sase-6e.6](sase-6e.6.md) | 2026-07-16 19:14:47 EDT |
| sase | [`5e234c0`](https://github.com/sase-org/sase/commit/5e234c07d7d3fc1b53e146cb2d4710be5df62fbc) | feat: complete notification gate compatibility rollout (sase-6e.7) | [sase-6e.7](sase-6e.7.md) | 2026-07-16 19:40:15 EDT |
| sase | [`a0dc62d`](https://github.com/sase-org/sase/commit/a0dc62d2fa5788eb06a5e60a7be14976c2f09eb5) | feat(notification-gates): finalize adapter-owned auto resolution (sase-6e) | [sase-6e](README.md) | 2026-07-16 20:25:16 EDT |
| sase-core | [`sase-core@f6e09fe`](https://github.com/sase-org/sase-core/commit/f6e09fee157aafa81658facad46f705362d89ebd) | fix(editor): describe auto arguments as gate-owned (sase-6e) | [sase-6e](README.md) | 2026-07-16 20:26:06 EDT |
| sase--plans | [`sase--plans@c70b065`](https://github.com/sase-org/sase--plans/commit/c70b065098a27a229ac2acba355fa9fe516937a1) | docs(plan): mark notification gates epic done (sase-6e) | [sase-6e](README.md) | 2026-07-16 20:26:49 EDT |
