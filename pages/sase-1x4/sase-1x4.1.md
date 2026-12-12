# Bead: sase-1x4.1 — Shared capability-rung policy in sase-core (fixes sase-1x3)

[Bead Pages](../README.md) / [sase-1x4](README.md) / sase-1x4.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6f.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6f.plan.md) · **Assignee:** `sase-1x4.1` · **Size:** medium
**Created:** 2026-12-11 20:38:04 EST · **Closed:** 2026-12-11 21:20:12 EST
**Plan:** [202612/escalation\_floors.md](https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors.md)

## Description

rung-policy-core: generalize the hijack rung lookup into a shared sase-core capability-rung module with effort dominance, top-model patterns, and a typed floor decision; move hijack onto it and add PyO3 bindings.

## Notes

[2026-12-12T02:19:58Z · sase-1x4.1] PROPOSED FOLLOW-UP: land the sase-core capability-rung change (commit linked sase-core checkout), move sase-core-revision.txt past it per docs/rust_backend.md, then close sase-1x3 citing this phase; this worker is not commit-authorized so the change is verified but uncommitted

[2026-12-12T02:20:03Z · sase-1x4.1] PROPOSED FOLLOW-UP: write the authorized decisions:escalation-floors memory record (below-floor human boundaries escalate before a human) once the escalation path stages land, per epic plan decision memory_decision_record=yes

[2026-12-12T02:20:12Z · sase-1x4.1] rung-policy-core done in linked sase-core checkout: new capability_rung module (rank max of lineage/alias-trail/dominance/top_models; typed escalation_decision with proceed/escalate/fail_open incl. floor_alias_fallback and provider_switched), hijack moved onto shared ranking with wire v2 + top_models, new PyO3 bindings; full gate sase tool run check succeeded (6428 core + 456 py tests, 0 failures); epic-symbols clean; change verified but uncommitted (no commit auth) so sase-1x3 stays open for the land agent

## Dependencies

- **Blocks:** [sase-1x4.2](sase-1x4.2.md) ✓ · ⧖ 2026-12-11
- **Blocks:** [sase-1x4.3](sase-1x4.3.md) ✓ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1x4.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.1/README.md) | [sase-1x4.1](sase-1x4.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@605d28a`](https://github.com/sase-org/sase-core/commit/605d28a9e582991170a150e10737fc9f51ff7d3e) | feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3) | [sase-1x4.1](sase-1x4.1.md) | 2026-12-11 21:21:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1x4.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-1x4.3][2] | Check prerequisite phases and landed core work relevant to this phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.3/README.md

<!-- sase:referenced-by:end -->
