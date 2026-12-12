# Bead: sase-1x4 — Escalation floors for questions, plan proposals, and stranded work

[Bead Pages](../README.md) / sase-1x4

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6f.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6f.plan.md) · **Assignee:** `sase-1x4.land`
**Created:** 2026-12-11 20:38:04 EST
**Plan:** [202612/escalation\_floors.md](https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/escalation_floors.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors.md

<!-- sase:links:end -->

## Description

A below-floor agent never reaches Bryan first. A question, plan proposal, or judgment strand (`kept`/`unclosed`) from an agent below its configured size floor goes to one bounded, durable, same-session successor at the floor. Bryan sees that boundary only from an at-floor agent, from the successor itself, or with a stated reason when no floor target exists. Every escalation records its outcome so the policy can be re-judged on data.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1x4.1](sase-1x4.1.md) | Shared capability-rung policy in sase-core (fixes sase-1x3) | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [sase-1x4.10](sase-1x4.10.md) | Escalation outcomes report | ✓ closed | small | 2026-12-11 | 1 | 1 |
| [sase-1x4.2](sase-1x4.2.md) | Escalation incident transitions and strand eligibility in sase-core | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [sase-1x4.3](sase-1x4.3.md) | Python facade, escalation config section, and floor facts | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [sase-1x4.4](sase-1x4.4.md) | Stage-time escalation for sase questions | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [sase-1x4.5](sase-1x4.5.md) | Stage-time escalation for sase plan propose | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [sase-1x4.6](sase-1x4.6.md) | Escalation chop for incident reconciliation and stranded recovery | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [sase-1x4.7](sase-1x4.7.md) | Agents tab escalation chip and withheld-boundary routes | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [sase-1x4.8](sase-1x4.8.md) | Manual Escalate action in the stranded-resolve modal | ✓ closed | small | 2026-12-11 | 1 | 1 |
| [sase-1x4.9](sase-1x4.9.md) | sase agent escalate CLI and /sase\_escalate skill | ✓ closed | medium | 2026-12-11 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1x4: Escalation floors for questions, plan proposals, and stranded work [in_progress]"]
    n1["sase-1x4.1: Shared capability-rung policy in sase-core (fixes sase-1x3) [closed]"]
    n2["sase-1x4.10: Escalation outcomes report [closed]"]
    n3["sase-1x4.2: Escalation incident transitions and strand eligibility in sase-core [closed]"]
    n4["sase-1x4.3: Python facade, escalation config section, and floor facts [closed]"]
    n5["sase-1x4.4: Stage-time escalation for sase questions [closed]"]
    n6["sase-1x4.5: Stage-time escalation for sase plan propose [closed]"]
    n7["sase-1x4.6: Escalation chop for incident reconciliation and stranded recovery [closed]"]
    n8["sase-1x4.7: Agents tab escalation chip and withheld-boundary routes [closed]"]
    n9["sase-1x4.8: Manual Escalate action in the stranded-resolve modal [closed]"]
    n10["sase-1x4.9: sase agent escalate CLI and /sase_escalate skill [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n1 -.-> n3
    n1 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
    n5 -.-> n6
    n5 -.-> n7
    n6 -.-> n2
    n6 -.-> n8
    n6 -.-> n10
    n7 -.-> n2
    n7 -.-> n9
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1x4.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.1/README.md) | [sase-1x4.1](sase-1x4.1.md) | 1 |
| [bbugyi200.athena.sase-1x4.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.10/README.md) | [sase-1x4.10](sase-1x4.10.md) | 1 |
| [bbugyi200.athena.sase-1x4.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.2/README.md) | [sase-1x4.2](sase-1x4.2.md) | 1 |
| [bbugyi200.athena.sase-1x4.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.3/README.md) | [sase-1x4.3](sase-1x4.3.md) | 1 |
| [bbugyi200.athena.sase-1x4.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.4/README.md) | [sase-1x4.4](sase-1x4.4.md) | 1 |
| [bbugyi200.athena.sase-1x4.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.5/README.md) | [sase-1x4.5](sase-1x4.5.md) | 1 |
| [bbugyi200.athena.sase-1x4.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.6/README.md) | [sase-1x4.6](sase-1x4.6.md) | 1 |
| [bbugyi200.athena.sase-1x4.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.7/README.md) | [sase-1x4.7](sase-1x4.7.md) | 1 |
| [bbugyi200.athena.sase-1x4.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.8/README.md) | [sase-1x4.8](sase-1x4.8.md) | 1 |
| [bbugyi200.athena.sase-1x4.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.9/README.md) | [sase-1x4.9](sase-1x4.9.md) | 1 |
| [bbugyi200.athena.sase-1x4.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.land/README.md) | [sase-1x4](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@605d28a`](https://github.com/sase-org/sase-core/commit/605d28a9e582991170a150e10737fc9f51ff7d3e) | feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3) | [sase-1x4.1](sase-1x4.1.md) | 2026-12-11 21:21:28 EST |
| sase-core | [`sase-core@fae916f`](https://github.com/sase-org/sase-core/commit/fae916ff7420c4fbfbdf548e1e8e42b96e8bfdc7) | feat(escalation-incident): add incident transitions and strand eligibility | [sase-1x4.2](sase-1x4.2.md) | 2026-12-11 22:03:30 EST |
| sase | [`3d128d1`](https://github.com/sase-org/sase/commit/3d128d1af4f661bcaab7fb41bf960864d1d12299) | feat(escalation): add Python floor facts and config | [sase-1x4.3](sase-1x4.3.md) | 2026-12-11 23:15:09 EST |
| sase | [`adbab2f`](https://github.com/sase-org/sase/commit/adbab2f65f090394a5281b0572f86e32cf792fd8) | feat(escalation): convert below-floor questions into pipe handoffs | [sase-1x4.4](sase-1x4.4.md) | 2026-12-12 00:05:07 EST |
| sase | [`72f29d1`](https://github.com/sase-org/sase/commit/72f29d12bd16eb35b87c759a0f82aa9cf3f9c849) | feat(plan): stage-time plan escalation to pipe successor below floor | [sase-1x4.5](sase-1x4.5.md) | 2026-12-12 00:53:25 EST |
| sase | [`0bb2abe`](https://github.com/sase-org/sase/commit/0bb2abeb3903f29a20828f363a8ccd99d8d44d8a) | feat(tui): surface escalation chip and withheld-boundary routes | [sase-1x4.7](sase-1x4.7.md) | 2026-12-12 01:40:03 EST |
| sase | [`40c461f`](https://github.com/sase-org/sase/commit/40c461f40d3f87285666b407029f953c1d1bb538) | feat(escalation): add bounded stranded recovery chop | [sase-1x4.6](sase-1x4.6.md) | 2026-12-12 02:11:36 EST |
| sase | [`7856fcc`](https://github.com/sase-org/sase/commit/7856fcc6b37c3ec06f67c5346d96294b9e1feaff) | feat(tui): add Escalate to the stranded-resolve modal | [sase-1x4.8](sase-1x4.8.md) | 2026-12-12 02:39:19 EST |
| sase | [`1dba70b`](https://github.com/sase-org/sase/commit/1dba70bc8c74db616b70200fd1fc0907319e6bae) | feat(agents): implement voluntary escalation via sase agent escalate | [sase-1x4.9](sase-1x4.9.md) | 2026-12-12 02:43:58 EST |
| sase | [`36ef1ab`](https://github.com/sase-org/sase/commit/36ef1ab1605e62ce32d39169151b699d990642a1) | feat(agent): report escalation incident outcomes | [sase-1x4.10](sase-1x4.10.md) | 2026-12-12 03:25:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1x4.4][1] | Need parent epic DECISIONS, notes, and overall design | 1 |
| read-by | [agent:sase-1x4.5][2] | parent epic context for phase 1x4.5 | 1 |
| read-by | [agent:sase-1x4.7][3] | Need parent epic scope and sibling phases | 1 |
| read-by | [agent:sase-1x4.8][4] | Need parent epic scope, phases, and whether earlier phases landed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.7/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.8/README.md

<!-- sase:referenced-by:end -->
