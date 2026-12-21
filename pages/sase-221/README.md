# Bead: sase-221 — Unwedge toobig\_split with fail-fast waits, swap-safe coordinators, and a single-file worst-first queue

[Bead Pages](../README.md) / sase-221

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7h.plan.md) · **Assignee:** `sase-221.land`
**Created:** 2026-12-21 11:57:02 EST
**Plan:** [202612/toobig\_split\_unwedge.md](https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/toobig_split_unwedge.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md

<!-- sase:links:end -->

## Description

One failed or interrupted split can never stall toobig_split for more than one scan cycle. Detached launch-admission coordinators survive code swaps and schema bumps without freezing. toobig_split drains the oversized-file backlog worst-first, one file per scan, without poison-pill retries. Today's wedged toobig-bh batch is cancelled cleanly after the fix is deployed on athena.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-221.1](sase-221.1.md) | AXE typed dispatch fails fast on failed wait\_on predecessors | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-221.2](sase-221.2.md) | Code-swap-aware and schema-safe launch-admission coordinator | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-221.3](sase-221.3.md) | sase axe batch list/cancel and recovery timestamp backfill fix | ◐ in_progress | medium | 2026-12-21 | 1 | 2 |
| [sase-221.4](sase-221.4.md) | split\_file macro Symvision hygiene | ✓ closed | small | 2026-12-21 | 1 | 1 |
| [sase-221.5](sase-221.5.md) | Worst-first single-file toobig\_split queue in bugyi-chops plus athena config | ✓ closed | medium | 2026-12-21 | 1 | 0 |
| [sase-221.6](sase-221.6.md) | Deploy on athena and cancel the wedged toobig-bh batch | ◐ in_progress | small | 2026-12-21 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-221: Unwedge toobig_split with fail-fast waits, swap-safe coordinators, and a single-file worst-first queue [in_progress]"]
    n1["sase-221.1: AXE typed dispatch fails fast on failed wait_on predecessors [closed]"]
    n2["sase-221.2: Code-swap-aware and schema-safe launch-admission coordinator [closed]"]
    n3["sase-221.3: sase axe batch list/cancel and recovery timestamp backfill fix [in_progress]"]
    n4["sase-221.4: split_file macro Symvision hygiene [closed]"]
    n5["sase-221.5: Worst-first single-file toobig_split queue in bugyi-chops plus athena config [closed]"]
    n6["sase-221.6: Deploy on athena and cancel the wedged toobig-bh batch [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n6
    n2 -.-> n3
    n2 -.-> n6
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-221.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.1/README.md) | [sase-221.1](sase-221.1.md) | 1 |
| [bbugyi200.athena.sase-221.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.2/README.md) | [sase-221.2](sase-221.2.md) | 1 |
| [bbugyi200.athena.sase-221.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-221.3.md) | [sase-221.3](sase-221.3.md) | 2 |
| [bbugyi200.athena.sase-221.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.4/README.md) | [sase-221.4](sase-221.4.md) | 1 |
| [bbugyi200.athena.sase-221.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.5/README.md) | [sase-221.5](sase-221.5.md) | 0 |
| [bbugyi200.athena.sase-221.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.6/README.md) | [sase-221.6](sase-221.6.md) | 0 |
| [bbugyi200.athena.sase-221.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.land/README.md) | [sase-221](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a024bf1`](https://github.com/sase-org/sase/commit/a024bf1e3272d1f2e664580db89cfd195a0c4490) | fix(macros): guide split file helper visibility | [sase-221.4](sase-221.4.md) | 2026-12-21 12:22:11 EST |
| sase | [`1e0a539`](https://github.com/sase-org/sase/commit/1e0a539e6d4faf64605e76d34f17b98dee44ccc5) | feat(coordinator): make launch-admission coordinator swap-aware and schema-safe | [sase-221.2](sase-221.2.md) | 2026-12-21 12:24:38 EST |
| sase | [`36def9c`](https://github.com/sase-org/sase/commit/36def9cf363d0628c21e09801016b66bcf97d117) | fix(axe): fail fast on failed typed waits | [sase-221.1](sase-221.1.md) | 2026-12-21 12:39:34 EST |
| sase | [`f533b0b`](https://github.com/sase-org/sase/commit/f533b0bd820cf9634feba1e4b20abf68c69b9297) | feat(axe): add batch list/cancel commands and fix recovery backfill timestamps | [sase-221.3](sase-221.3.md) | 2026-12-21 12:45:08 EST |
| sase | [`ab5dfd5`](https://github.com/sase-org/sase/commit/ab5dfd5793bea5103f1b008892f921b9528b1f05) | fix(axe): clear stale epic-symbol row, privatize batch\_cli helpers, fix test timestamps | [sase-221.3](sase-221.3.md) | 2026-12-21 13:21:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-221.2][1] | Need parent epic scope and plan path | 1 |
| read-by | [agent:sase-221.5][2] | Need parent epic scope, phases, and notes for toobig-queue context | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.5/README.md

<!-- sase:referenced-by:end -->
