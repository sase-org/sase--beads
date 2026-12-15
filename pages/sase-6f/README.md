# Bead: sase-6f — User-defined Telegram slash commands

[Bead Pages](../README.md) / sase-6f

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-16 15:30:09 EDT · **Closed:** 2026-07-16 17:01:48 EDT
**Plan:** [202607/telegram\_custom\_commands.md](https://github.com/sase-org/sase--plans/blob/main/202607/telegram_custom_commands.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/telegram_custom_commands.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/telegram_custom_commands.md

<!-- sase:links:end -->

## Description

Custom Telegram slash commands can be declared in sase's config and executed by the sase-telegram inbound chop, and a new /tasks command sends a polished PDF of the ~/bob/dash.md task queries with a descriptive caption message.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-6f.1](sase-6f.1.md) | telegram.commands config surface in sase core | ✓ closed | small | 2026-07-16 | 1 | 1 |
| [sase-6f.2](sase-6f.2.md) | Custom command dispatch and delivery in sase-telegram | ✓ closed | small | 2026-07-16 | 0 | 0 |
| [sase-6f.3](sase-6f.3.md) | /tasks report script and config in chezmoi | ✓ closed | small | 2026-07-16 | 0 | 0 |
| [sase-6f.4](sase-6f.4.md) | End-to-end smoke of /tasks delivery | ✓ closed | small | 2026-07-16 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-6f: User-defined Telegram slash commands [closed]"]
    n1["sase-6f.1: telegram.commands config surface in sase core [closed]"]
    n2["sase-6f.2: Custom command dispatch and delivery in sase-telegram [closed]"]
    n3["sase-6f.3: /tasks report script and config in chezmoi [closed]"]
    n4["sase-6f.4: End-to-end smoke of /tasks delivery [closed]"]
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
| [bbugyi200.athena.sase-6f](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-6f.md) | [sase-6f](README.md) | 0 |
| [bbugyi200.athena.sase-6f.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6f.1/README.md) | [sase-6f.1](sase-6f.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0333dcf`](https://github.com/sase-org/sase/commit/0333dcf68aff95efb7f090b7e3d3cecb7f8092ea) | feat(config): add Telegram command configuration (sase-6f.1) | [sase-6f.1](sase-6f.1.md) | 2026-07-16 15:43:28 EDT |
