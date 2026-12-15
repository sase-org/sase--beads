# Bead: sase-63 — Dismiss open question notifications when agents are killed

[Bead Pages](../README.md) / sase-63

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-15 09:47:55 EDT · **Closed:** 2026-07-15 10:38:17 EDT
**Plan:** [202607/question\_notification\_kill\_cleanup.md](https://github.com/sase-org/sase--plans/blob/main/202607/question_notification_kill_cleanup.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/question_notification_kill_cleanup.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/question_notification_kill_cleanup.md

<!-- sase:links:end -->

## Description

Every successful agent-kill surface dismisses notifications associated with the killed agent, including open UserQuestion notifications routed through a child phase and its visible root agent, without broadening matches to unrelated agents or allowing notification cleanup failures to invalidate a successful kill.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-63.1](sase-63.1.md) | Root-aware notification matching in sase-core | ✓ closed | small | 2026-07-15 | 1 | 1 |
| [sase-63.2](sase-63.2.md) | Named-agent kill cleanup and end-to-end regressions | ✓ closed | small | 2026-07-15 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-63: Dismiss open question notifications when agents are killed [closed]"]
    n1["sase-63.1: Root-aware notification matching in sase-core [closed]"]
    n2["sase-63.2: Named-agent kill cleanup and end-to-end regressions [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-63](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-63.md) | [sase-63](README.md) | 0 |
| [bbugyi200.athena.sase-63.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-63.1/README.md) | [sase-63.1](sase-63.1.md) | 1 |
| [bbugyi200.athena.sase-63.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-63.2/README.md) | [sase-63.2](sase-63.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@be7c3fd`](https://github.com/sase-org/sase-core/commit/be7c3fd56f6074f5d3cb20cf80b40be6346882fe) | fix(notifications): match root agent identities (sase-63.1) | [sase-63.1](sase-63.1.md) | 2026-07-15 10:09:32 EDT |
| sase | [`6047ada`](https://github.com/sase-org/sase/commit/6047ada2e930aaaba56a5b93b09d9cd94747f087) | fix: dismiss notifications after named-agent kills (sase-63.2) | [sase-63.2](sase-63.2.md) | 2026-07-15 10:27:03 EDT |
