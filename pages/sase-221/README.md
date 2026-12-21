# Bead: sase-221 — Unwedge toobig\_split with fail-fast waits, swap-safe coordinators, and a single-file worst-first queue

[Bead Pages](../README.md) / sase-221

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7h.plan.md) · **Assignee:** `sase-221.land`
**Created:** 2026-12-21 11:57:02 EST
**Plan:** [202612/toobig\_split\_unwedge.md](https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md)

## Description

One failed or interrupted split can never stall toobig_split for more than one scan cycle. Detached launch-admission coordinators survive code swaps and schema bumps without freezing. toobig_split drains the oversized-file backlog worst-first, one file per scan, without poison-pill retries. Today's wedged toobig-bh batch is cancelled cleanly after the fix is deployed on athena.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-221.1](sase-221.1.md) | AXE typed dispatch fails fast on failed wait\_on predecessors | ◐ in_progress | medium | 2026-12-21 | 0 | 0 |
| [sase-221.2](sase-221.2.md) | Code-swap-aware and schema-safe launch-admission coordinator | ◐ in_progress | medium | 2026-12-21 | 0 | 0 |
| [sase-221.3](sase-221.3.md) | sase axe batch list/cancel and recovery timestamp backfill fix | ◐ in_progress | medium | 2026-12-21 | 0 | 0 |
| [sase-221.4](sase-221.4.md) | split\_file macro Symvision hygiene | ◐ in_progress | small | 2026-12-21 | 0 | 0 |
| [sase-221.5](sase-221.5.md) | Worst-first single-file toobig\_split queue in bugyi-chops plus athena config | ◐ in_progress | medium | 2026-12-21 | 0 | 0 |
| [sase-221.6](sase-221.6.md) | Deploy on athena and cancel the wedged toobig-bh batch | ◐ in_progress | small | 2026-12-21 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-221: Unwedge toobig_split with fail-fast waits, swap-safe coordinators, and a single-file worst-first queue [in_progress]"]
    n1["sase-221.1: AXE typed dispatch fails fast on failed wait_on predecessors [in_progress]"]
    n2["sase-221.2: Code-swap-aware and schema-safe launch-admission coordinator [in_progress]"]
    n3["sase-221.3: sase axe batch list/cancel and recovery timestamp backfill fix [in_progress]"]
    n4["sase-221.4: split_file macro Symvision hygiene [in_progress]"]
    n5["sase-221.5: Worst-first single-file toobig_split queue in bugyi-chops plus athena config [in_progress]"]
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
