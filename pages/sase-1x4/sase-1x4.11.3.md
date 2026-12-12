# Bead: sase-1x4.11.3 — Chop reconciliation of reserved, lost, and chained question and plan incidents

[Bead Pages](../README.md) / [sase-1x4.11](sase-1x4.11.md) / sase-1x4.11.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1x4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1x4.land.md) · **Assignee:** `sase-1x4.11.3` · **Size:** medium
**Created:** 2026-12-12 03:52:25 EST · **Closed:** 2026-12-12 04:56:21 EST
**Plan:** [202612/escalation\_floors\_landing\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors_landing_fixes.md)

## Description

incident-reconciliation: the escalation chop settles never-adopted reserved incidents, lost successors, and crashes further down a successor chain, counts outcomes apart from chop errors, and reconciles fairly with a cursor.

## Notes

[2026-12-12T09:56:12Z · sase-1x4.11.3] PROPOSED FOLLOW-UP: Add the missing accepted-status metadata to the escalation-floors decision record (decisions:escalation-floors); skipped per epic plan memory_decision_metadata=no

[2026-12-12T09:56:21Z · sase-1x4.11.3] Chop reconciles never-adopted reserved incidents (cancel on discard/kill, fail with escalation never adopted), lost successors past grace, and lineage chain heads; outcomes counted separately from chop errors (check_error only on errors); fair incident cursor with terminal filtering; TUI Stop cancels reserved; reserve stores predecessor artifacts dir. Tests: 13 chop + 6 TUI + escalation suites pass; sase tool run check triage pass.

## Dependencies

- **Depends on:** [sase-1x4.11.1](sase-1x4.11.1.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [sase-1x4.11.4](sase-1x4.11.4.md) ◐ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1x4.11.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.11.3/README.md) | [sase-1x4.11.3](sase-1x4.11.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1daf140`](https://github.com/sase-org/sase/commit/1daf1401fac5c54b71d61c8ea521fa8553432f75) | feat(escalation): reconcile reserved, lost, and chained incidents in chop | [sase-1x4.11.3](sase-1x4.11.3.md) | 2026-12-12 04:57:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1x4.11.3][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.11.3/README.md

<!-- sase:referenced-by:end -->
