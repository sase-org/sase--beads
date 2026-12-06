# Bead: sase-1wp — Stop hijack recovery from killing slow-booting successors

[Bead Pages](../README.md) / sase-1wp

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kh](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1kh.md) · **Assignee:** `sase-1wp.land`
**Created:** 2026-12-06 08:40:51 EST
**Plan:** [202612/hijack\_recovery\_ack\_timeout.md](https://github.com/sase-org/sase--plans/blob/main/202612/hijack_recovery_ack_timeout.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/hijack_recovery_ack_timeout.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/hijack_recovery_ack_timeout.md

<!-- sase:links:end -->

## Description

Escalate, Continue, Instruct, and Rerun on a hijacked agent settle reliably even when the successor's runner bootstrap takes longer than 20 s. A recovery whose successor dies before acknowledging never stays stuck in RECOVERING…; it returns to held with its workspace custody restored, including the bob-cli-us.1--3 record that is stuck today.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1wp.1](sase-1wp.1.md) | Liveness-aware successor confirmation in the recovery executor | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [sase-1wp.2](sase-1wp.2.md) | Rust reconcile outcome for a vacated successor | ✓ closed | small | 2026-12-06 | 1 | 1 |
| [sase-1wp.3](sase-1wp.3.md) | Observe vacated successors and restore custody on reconcile | ✓ closed | medium | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1wp: Stop hijack recovery from killing slow-booting successors [in_progress]"]
    n1["sase-1wp.1: Liveness-aware successor confirmation in the recovery executor [closed]"]
    n2["sase-1wp.2: Rust reconcile outcome for a vacated successor [closed]"]
    n3["sase-1wp.3: Observe vacated successors and restore custody on reconcile [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wp.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wp.1/README.md) | [sase-1wp.1](sase-1wp.1.md) | 1 |
| [bbugyi200.athena.sase-1wp.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wp.2.md) | [sase-1wp.2](sase-1wp.2.md) | 1 |
| [bbugyi200.athena.sase-1wp.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wp.3/README.md) | [sase-1wp.3](sase-1wp.3.md) | 1 |
| [bbugyi200.athena.sase-1wp.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wp.land/README.md) | [sase-1wp](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@1958d25`](https://github.com/sase-org/sase-core/commit/1958d256e923a12512d1638fe47be33b0c537c1c) | feat(agent-hijack): add vacated successor kind returning to held | [sase-1wp.2](sase-1wp.2.md) | 2026-12-06 09:01:05 EST |
| sase | [`eba5c78`](https://github.com/sase-org/sase/commit/eba5c7852a69111c0d243905e7515b618b6abd77) | feat(hijack): add liveness-aware successor ack-wait with retain on ceiling | [sase-1wp.1](sase-1wp.1.md) | 2026-12-06 09:06:56 EST |
| sase | [`badb8b2`](https://github.com/sase-org/sase/commit/badb8b2a142f66a1112bc94f6dd284fd12ed85ee) | feat(hijack): restore custody for vacated successors | [sase-1wp.3](sase-1wp.3.md) | 2026-12-06 10:29:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wp.1][1] | Need epic scope and plan context | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wp.1/README.md

<!-- sase:referenced-by:end -->
