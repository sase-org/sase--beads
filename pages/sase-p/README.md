# Bead: sase-p — retired chat plugin: Google Chat integration plugin

[Bead Pages](../README.md) / sase-p

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-04-24 22:42:55 EDT · **Closed:** 2026-04-24 23:23:50 EDT
**Plan:** [202604/retired\_chat\_plugin.md](https://github.com/sase-org/sase--plans/blob/main/202604/retired_chat_plugin.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202604/retired_chat_plugin.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202604/retired_chat_plugin.md

<!-- sase:links:end -->

## Description

Build a new retired chat plugin plugin repository that mirrors sase-telegram functionality but speaks Google Chat. Ships sase_chop_gc_outbound and sase_chop_gc_inbound chops driven by the gchat CLI.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-p.1](sase-p.1.md) | Phase 1 — Repo scaffolding + gchat CLI client + reusable infrastructure | ✓ closed | small | 2026-04-24 | 0 | 0 |
| [sase-p.2](sase-p.2.md) | Phase 2 — Outbound formatting (notification → Google Chat markdown + numbered options) | ✓ closed | small | 2026-04-24 | 0 | 0 |
| [sase-p.3](sase-p.3.md) | Phase 3 — Inbound logic (pure functions over gchat list-messages output) | ✓ closed | small | 2026-04-24 | 0 | 0 |
| [sase-p.4](sase-p.4.md) | Phase 4 — Entry-point scripts + integration tests + docs + final README | ✓ closed | small | 2026-04-24 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-p: retired chat plugin: Google Chat integration plugin [closed]"]
    n1["sase-p.1: Phase 1 — Repo scaffolding + gchat CLI client + reusable infrastructure [closed]"]
    n2["sase-p.2: Phase 2 — Outbound formatting (notification → Google Chat markdown + numbered options) [closed]"]
    n3["sase-p.3: Phase 3 — Inbound logic (pure functions over gchat list-messages output) [closed]"]
    n4["sase-p.4: Phase 4 — Entry-point scripts + integration tests + docs + final README [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```
