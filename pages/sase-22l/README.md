# Bead: sase-22l — Fix the most pressing defects behind the last day of task beads

[Bead Pages](../README.md) / sase-22l

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pj--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pj.md) · **Assignee:** `sase-22l.land`
**Created:** 2026-12-21 17:55:09 EST
**Plan:** [202612/fix\_pressing\_recent\_task\_beads.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_pressing_recent_task_beads.md)

## Description

Master CI is green again, Rust builds and sase update work on every host, and the scheduler jobs that filed error digests in the 24-hour window stop failing, with every task bead those defects produced closed with evidence.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-22l.1](sase-22l.1.md) | Clear every deterministic failure on the master tip | ◐ in_progress | small | 2026-12-21 | 0 | 0 |
| [sase-22l.2](sase-22l.2.md) | Stop a broken sccache server from failing Rust builds | ◐ in_progress | medium | 2026-12-21 | 0 | 0 |
| [sase-22l.3](sase-22l.3.md) | Release the code-swap lock once a strand escalation has launched | ◐ in_progress | medium | 2026-12-21 | 0 | 0 |
| [sase-22l.4](sase-22l.4.md) | Find just and cargo when sase update runs over non-login SSH | ◐ in_progress | small | 2026-12-21 | 0 | 0 |
| [sase-22l.5](sase-22l.5.md) | Fix the replayed-launch error and the escalation job timeouts | ◐ in_progress | medium | 2026-12-21 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-22l: Fix the most pressing defects behind the last day of task beads [in_progress]"]
    n1["sase-22l.1: Clear every deterministic failure on the master tip [in_progress]"]
    n2["sase-22l.2: Stop a broken sccache server from failing Rust builds [in_progress]"]
    n3["sase-22l.3: Release the code-swap lock once a strand escalation has launched [in_progress]"]
    n4["sase-22l.4: Find just and cargo when sase update runs over non-login SSH [in_progress]"]
    n5["sase-22l.5: Fix the replayed-launch error and the escalation job timeouts [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
```
