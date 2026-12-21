# Bead: sase-221.4 — split\_file macro Symvision hygiene

[Bead Pages](../README.md) / [sase-221](README.md) / sase-221.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7h.plan.md) · **Assignee:** `sase-221.4` · **Size:** small
**Created:** 2026-12-21 11:57:05 EST · **Closed:** 2026-12-21 12:20:27 EST
**Plan:** [202612/toobig\_split\_unwedge.md](https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md)

## Description

split-macro: tighten the split_file macro so automated splits keep single-module helpers underscore-prefixed (tests do not keep a public name alive in Symvision) and recover from a missing sase-bob checkout during the Symvision lint.

## Notes

[2026-12-21T17:20:15Z · sase-221.4] PROPOSED FOLLOW-UP: Refresh or repair the linked sase-bob checkout so Symvision pragmas for BeadBindingError, BeadBindingConflictError, BindTurnBeadResult, bind_turn_bead, and launch_proc_status resolve; sase tool run check reached Symvision and failed on these pre-existing external-reference mismatches.

[2026-12-21T17:20:27Z · sase-221.4] Updated split_file guidance to keep single-module helpers underscore-prefixed despite test usage and to open a missing sase-bob checkout before retrying Symvision. Formatting passed; sase tool run check reached Symvision but failed on five sase-bob external-reference mismatches, recorded as a proposed follow-up.

## Dependencies

- **Blocks:** [sase-221.6](sase-221.6.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-221.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.4/README.md) | [sase-221.4](sase-221.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a024bf1`](https://github.com/sase-org/sase/commit/a024bf1e3272d1f2e664580db89cfd195a0c4490) | fix(macros): guide split file helper visibility | [sase-221.4](sase-221.4.md) | 2026-12-21 12:22:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-221.4][1] | Need phase scope, notes, and design file before continuing assigned work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.4/README.md

<!-- sase:referenced-by:end -->
