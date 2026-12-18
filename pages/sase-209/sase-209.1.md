# Bead: sase-209.1 — Add relaunch\_in\_flight ownership to sase-core

[Bead Pages](../README.md) / [sase-209](README.md) / sase-209.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1od](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1od.md) · **Assignee:** `sase-209.1` · **Size:** small
**Created:** 2026-12-18 11:28:17 EST · **Closed:** 2026-12-18 12:02:34 EST
**Plan:** [202612/suppress\_stranded\_on\_kill\_and\_edit.md](https://github.com/sase-org/sase--plans/blob/main/202612/suppress_stranded_on_kill_and_edit.md)

## Description

core-relaunch-ownership: add additive relaunch_in_flight wire fields and owned/relaunch classification to sase-core stranded-work and zombie-plan evaluators.

## Notes

[2026-12-18T17:02:34Z · sase-209.1] Added additive relaunch_in_flight to StrandedWorkBeadFactsWire (schema v2) and ZombiePlanOwnerFactsWire (schema v1) with STRANDED_OWNER_RELAUNCH=owned/relaunch after bead_owner; wired into evaluate_zombie_plans. Added 6 stranded-work, 2 zombie-plan, and 2 PyO3 round-trip tests. sase tool run check in sase-core passed exit 0.

## Dependencies

- **Blocks:** [sase-209.2](sase-209.2.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-209.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-209.1/README.md) | [sase-209.1](sase-209.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@941b430`](https://github.com/sase-org/sase-core/commit/941b4303bfc8be9024dc718bb85fd62d9da17192) | feat(core): add relaunch\_in\_flight ownership to stranded-work and zombie-plan evaluators | [sase-209.1](sase-209.1.md) | 2026-12-18 12:03:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-209.1][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-209.1/README.md

<!-- sase:referenced-by:end -->
