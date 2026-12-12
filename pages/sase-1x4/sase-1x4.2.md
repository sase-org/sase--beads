# Bead: sase-1x4.2 — Escalation incident transitions and strand eligibility in sase-core

[Bead Pages](../README.md) / [sase-1x4](README.md) / sase-1x4.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6f.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6f.plan.md) · **Assignee:** `sase-1x4.2` · **Size:** medium
**Created:** 2026-12-11 20:38:04 EST · **Closed:** 2026-12-11 22:02:23 EST
**Plan:** [202612/escalation\_floors.md](https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors.md)

## Description

incident-ledger-core: add the escalation incident wire, its pure state transitions, and the stranded-episode eligibility function, with bindings.

## Notes

[2026-12-12T03:02:23Z · sase-1x4.2] Added sase-core escalation_incident: reserved→launched→terminal transitions with identity-keyed replay, one-incident-per-episode budget (questions/plans share a session key), and strand_escalation_eligible covering every skip reason. just check in sase-core passed (sase tool run bca5a7c45b5afe57b96189bf86b23277).

## Dependencies

- **Depends on:** [sase-1x4.1](sase-1x4.1.md) ✓ · ⧖ 2026-12-11
- **Blocks:** [sase-1x4.4](sase-1x4.4.md) ◐ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1x4.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.2/README.md) | [sase-1x4.2](sase-1x4.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@fae916f`](https://github.com/sase-org/sase-core/commit/fae916ff7420c4fbfbdf548e1e8e42b96e8bfdc7) | feat(escalation-incident): add incident transitions and strand eligibility | [sase-1x4.2](sase-1x4.2.md) | 2026-12-11 22:03:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1x4.2][1] | Need the phase scope and design file | 4 |
| read-by | [agent:sase-1x4.3][2] | Check prerequisite phases and landed core work relevant to this phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.3/README.md

<!-- sase:referenced-by:end -->
