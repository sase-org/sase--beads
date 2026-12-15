# Bead: sase-8c — Priority-aware runner-slot queue via %wait(priority=...)

[Bead Pages](../README.md) / sase-8c

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-20 14:10:58 EDT
**Plan:** [202607/wait\_priority\_directive.md](https://github.com/sase-org/sase--plans/blob/main/202607/wait_priority_directive.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/wait_priority_directive.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/wait_priority_directive.md

<!-- sase:links:end -->

## Description

The %wait directive gains an integer priority= keyword (default 10) that orders SASE's max-runner slot queue: lower values are admitted first, and equal priorities keep today's longest-waiting-first FIFO order. As the first consumer, the toobig_split chop in bugyi-chops launches all of its split agents at priority 20.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-8c.1](sase-8c.1.md) | Rust core waiting-marker wire and %wait completion | ✓ closed | small | 2026-07-20 | 1 | 1 |
| [sase-8c.2](sase-8c.2.md) | Parse %wait(priority=...) and make admission priority-aware | ✓ closed | medium | 2026-07-20 | 1 | 1 |
| [sase-8c.3](sase-8c.3.md) | toobig\_split proposals launch at priority 20 | ✓ closed | small | 2026-07-20 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-8c: Priority-aware runner-slot queue via %wait(priority=...) [closed]"]
    n1["sase-8c.1: Rust core waiting-marker wire and %wait completion [closed]"]
    n2["sase-8c.2: Parse %wait(priority=...) and make admission priority-aware [closed]"]
    n3["sase-8c.3: toobig_split proposals launch at priority 20 [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8c.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8c.1/README.md) | [sase-8c.1](sase-8c.1.md) | 1 |
| [bbugyi200.athena.sase-8c.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8c.2.md) | [sase-8c.2](sase-8c.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@82c7efa`](https://github.com/sase-org/sase-core/commit/82c7efa5bc83aa13806b9f358be8facafb976b50) | feat(wait): expose queue priority in scans and completions (sase-8c.1) | [sase-8c.1](sase-8c.1.md) | 2026-07-20 14:19:51 EDT |
| sase | [`46c2f06`](https://github.com/sase-org/sase/commit/46c2f0622a4998cf01e997a147df5c600ee1bae7) | feat: prioritize runner-slot wait admission (sase-8c.2) | [sase-8c.2](sase-8c.2.md) | 2026-07-20 14:49:41 EDT |
