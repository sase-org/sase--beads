# Bead: sase-1x4.9 — sase agent escalate CLI and /sase\_escalate skill

[Bead Pages](../README.md) / [sase-1x4](README.md) / sase-1x4.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6f.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6f.plan.md) · **Assignee:** `sase-1x4.9` · **Size:** medium
**Created:** 2026-12-11 20:38:06 EST · **Closed:** 2026-12-12 02:10:37 EST
**Plan:** [202612/escalation\_floors.md](https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1x5][1] | sase-1x4.9 added agent escalate / sase_escalate to the same guard deny lists; the bypass applies to them |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1x5/README.md

<!-- sase:links:end -->

## Description

escalate-cli-skill: add the voluntary sase agent escalate command and the /sase_escalate skill source, cross-link related skills, amend /sase_handoff's restriction, and extend the helper guard.

## Notes

[2026-12-12T07:10:37Z · sase-1x4.9] Voluntary escalation landed: sase agent escalate CLI (-r required, -q/-p payloads, --json; refuses at top rung, stages one pipe via shared conversion), stage_voluntary_handoff in new escalation_voluntary.py (voluntary floor = ladder top, pinned bypass), sase_escalate skill + cross-links + handoff carve-out, helper guard deny lists, fingerprints synced. Verified: just lint exit 0; 22 new tests + 106 parser/guard/marker + 56 neighboring escalation tests pass; tool-run check lane 64667 passed with 1 failure in kind coverage for the new questions slot, fixed via completion hint + spec re-sync (kind coverage now 7/7).

## Dependencies

- **Depends on:** [sase-1x4.5](sase-1x4.5.md) ✓ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1x4.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.9/README.md) | [sase-1x4.9](sase-1x4.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1dba70b`](https://github.com/sase-org/sase/commit/1dba70bc8c74db616b70200fd1fc0907319e6bae) | feat(agents): implement voluntary escalation via sase agent escalate | [sase-1x4.9](sase-1x4.9.md) | 2026-12-12 02:43:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1x4.9][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.9/README.md

<!-- sase:referenced-by:end -->
