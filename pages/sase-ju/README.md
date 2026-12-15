# Bead: sase-ju — Bead waits must never block silently on an unresolvable bead store

[Bead Pages](../README.md) / sase-ju

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.y4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.y4/README.md) · **Assignee:** `sase-ju.land`
**Created:** 2026-08-12 07:29:04 EDT · **Closed:** 2026-08-12 08:14:47 EDT
**Plan:** [202608/bead\_wait\_store\_diagnostics.md](https://github.com/sase-org/sase--plans/blob/main/202608/bead_wait_store_diagnostics.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/bead_wait_store_diagnostics.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/bead_wait_store_diagnostics.md

<!-- sase:links:end -->

## Description

A bead-gated agent wait that cannot be decided — because the project's bead store is unresolvable, or because a waited-on bead is absent from a readable store — is reported as a distinct, attributable condition on the waiter, its chops, `sase doctor`, and ACE, instead of blocking forever behind an ordinary WAITING status.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-ju.1](sase-ju.1.md) | One project bead-store resolver with an explicit availability result | ✓ closed | medium | 2026-08-12 | 0 | 0 |
| [sase-ju.2](sase-ju.2.md) | Structured blocked reasons through the wait barrier | ✓ closed | medium | 2026-08-12 | 1 | 0 |
| [sase-ju.3](sase-ju.3.md) | Doctor check, notification, and waiter rendering | ✓ closed | medium | 2026-08-12 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-ju: Bead waits must never block silently on an unresolvable bead store [closed]"]
    n1["sase-ju.1: One project bead-store resolver with an explicit availability result [closed]"]
    n2["sase-ju.2: Structured blocked reasons through the wait barrier [closed]"]
    n3["sase-ju.3: Doctor check, notification, and waiter rendering [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ju.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ju.2/README.md) | [sase-ju.2](sase-ju.2.md) | 0 |
| [bbugyi200.athena.sase-ju.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ju.3/README.md) | [sase-ju.3](sase-ju.3.md) | 0 |
| [bbugyi200.athena.sase-ju.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ju.land/README.md) | [sase-ju](README.md) | 0 |
