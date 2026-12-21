# Bead: sase-221.1 — AXE typed dispatch fails fast on failed wait\_on predecessors

[Bead Pages](../README.md) / [sase-221](README.md) / sase-221.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7h.plan.md) · **Assignee:** `sase-221.1` · **Size:** medium
**Created:** 2026-12-21 11:57:04 EST · **Closed:** 2026-12-21 12:28:16 EST
**Plan:** [202612/toobig\_split\_unwedge.md](https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md)

## Description

wait-fail-fast: in the AXE typed-admission dispatcher, skip a structured wait_on dependent as dependency_failed (cascading) when its nearest launched ancestor settled unsuccessfully, keep %wait injection for succeeded predecessors, stop %wait: from splicing into prose after an inline #gh: tag, update the scheduler-jobs docs, and resolve sase-20m.

## Notes

[2026-12-21T17:27:30Z · sase-221.1] PROPOSED FOLLOW-UP: Resolve the four pre-existing ACE Symvision unused-public symbols before requiring a green full check — DismissedLookupIndex and dismissed_lookup_for_snapshot (recorded by sase-21s.6 note #3), plus projected_detail_row_version and provider_badge_markup (tracked by sase-21y). Their defining files are unchanged in this phase; the same clean-base findings reproduced after opening sase-bob.

[2026-12-21T17:28:16Z · sase-221.1] Implemented local failed-predecessor fail-fast and cascade handling, preserved successful and remote named waits, fixed inline #gh tag prompt placement, updated lifecycle/history and scheduler docs, and closed folded sase-20m. Focused tests passed (15). sase tool run check reached Symvision but failed on four pre-existing ACE unused-public symbols recorded in this bead's follow-up; epic-symbol check is clear.

## Dependencies

- **Blocks:** [sase-221.6](sase-221.6.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-221.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.1/README.md) | [sase-221.1](sase-221.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`36def9c`](https://github.com/sase-org/sase/commit/36def9cf363d0628c21e09801016b66bcf97d117) | fix(axe): fail fast on failed typed waits | [sase-221.1](sase-221.1.md) | 2026-12-21 12:39:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-221.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.1/README.md

<!-- sase:referenced-by:end -->
