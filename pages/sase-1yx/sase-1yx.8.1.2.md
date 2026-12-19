# Bead: sase-1yx.8.1.2 — bob-cli · targeted note/line request preview and sparse progress and report\_artifact keys

[Bead Pages](../README.md) / [sase-1yx.8.1](sase-1yx.8.1.md) / sase-1yx.8.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.md) · **Assignee:** `sase-1yx.8.1.2` · **Size:** medium
**Created:** 2026-12-17 15:30:15 EST · **Closed:** 2026-12-17 17:09:17 EST
**Plan:** [202612/bob\_loop\_epic4\_real\_mix.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic4_real_mix.md)

## Description

bob-cli-contracts: add read-only --note/--line targeting to bob agents requests and strictly additive schema-1 sparse dispatch keys progress and report_artifact on Agent Note v1 (update -O dispatch, list, show, inert boundary, and docs).

## Notes

[2026-12-17T22:08:54Z · sase-1yx.8.1.2] PROPOSED FOLLOW-UP: bob-obsidian lib test native::capture::took::assemble::tests::settled_day_survives_production_reconcile_twice fails identically on the clean base tree (verified via stash: base run 10344 passed, 1 failed on that same test), so it is pre-existing and unrelated to bob-cli-contracts; passes in isolation, fails under full-lib parallel load with vault-maintenance lock contention

[2026-12-17T22:09:17Z · sase-1yx.8.1.2] bob-cli-contracts done: --note/--line targeting on bob agents requests (same schema-1 JSON, invalid_locator/task_not_found/not_a_task typed) and sparse progress (40ch) + report_artifact (160ch) dispatch keys via -O dispatch (-P/-T), inert through inert_single_line, idempotent with empty-clears, older generations never overwrite; list/show JSON carry nulls when unset; docs/agents.md + generated CLI reference updated; completion kinds entries added; verified: agents lib 99 ok, completion kinds 3 ok, cli help+docs_reference 3 ok, docs-check green, manual --note/--line and progress/report_artifact round-trip/inert/idempotent/clear verified; full-workspace check has one pre-existing lib flake (settled_day_survives_production_reconcile_twice, reproduces identically on clean base, recorded as PROPOSED FOLLOW-UP)

## Dependencies

- **Blocks:** [sase-1yx.8.1.4](sase-1yx.8.1.4.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1yx.8.1.6](sase-1yx.8.1.6.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.8.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.2/README.md) | [sase-1yx.8.1.2](sase-1yx.8.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.2][1] | Need full phase scope including notes and design pointers | 5 |
| read-by | [agent:sase-1yx.8.1.4][2] | Check closed dependency notes and contracts | 1 |
| read-by | [agent:sase-1yx.8.1.6][3] | Need dependency context for sparse progress and report_artifact | 1 |
| read-by | [agent:sase-1yx.8.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md

<!-- sase:referenced-by:end -->
