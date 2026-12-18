# Bead: sase-1yx.8.1 — Bob loop epic 4 · real mix: research and plan modes, Delegate, Agents dash, and life-area opt-in

[Bead Pages](../README.md) / [sase-1yx.8](sase-1yx.8.md) / sase-1yx.8.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.md) · **Assignee:** `sase-1yx.8.1.land`
**Created:** 2026-12-17 15:30:14 EST
**Plan:** [202612/bob\_loop\_epic4\_real\_mix.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic4_real_mix.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_loop_epic4_real_mix.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic4_real_mix.md

<!-- sase:links:end -->

## Description

Land #agent_research (lead-only binding, canonical file:explicit registration into the research-highlights / #ref flow), #agent_plan (plan gate as Needs you, child epic as Epic · k/n, opt-in delegated parent close for bob tasks only), Task Card Delegate with route and visibility preview, the Agents dash grouped by delegation, and multi-store private life-area verification — all inert behind default-off switches until rollout-4.

## Notes

[2026-12-18T13:34:11Z · sase-1yx.8.1.8.1.land--1] DISCOVERED ISSUE: Clean-base sase-bob guarded check (env -u BOB_E2E_BIN sase tool run check, tool run 1fee911dd3754a547dad2f01bd5576d4; also reproduced on clean base across child phases sase-1yx.8.1.8.1.1 through sase-1yx.8.1.8.1.6, e.g. 58d7efea5523e99e7addbf9775cbefd1 and 9790877d3d8b1a53a7e5f54488649ef1) fails 8 tests in sase-bob/tests/test_harvest.py and drops unit coverage to 87.94% (below the 90% gate; ruff check/format and mypy pass). Root cause: phase sase-1yx.8.1.5 commit 85289a9 added Harness.claim_plan asserting request.size == 'large' at tests/test_harvest.py:177, but bob_sase.ledger.rows.Request has no size attribute (size lives on the drafted bead/note). Phase sase-1yx.8.1.5 missed the failures because its pytest env had released SASE 0.18.1 lacking sase.bead.approved_launch. Proposed by sase-1yx.8.1.8.1.1-.6 and routed here via /sase_new_task because sase-1yx.8.1 directly introduced the defect and its land agent requires sase-bob check >= 90% coverage.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.8.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.land/README.md) | [sase-1yx.8.1](sase-1yx.8.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.2][1] | Need parent epic scope and decisions | 1 |
| read-by | [agent:sase-1yx.8.1.3][2] | Need parent epic details and decisions | 2 |
| read-by | [agent:sase-1yx.8.1.4][3] | Check parent epic DECISIONS and notes | 1 |
| read-by | [agent:sase-1yx.8.1.5][4] | Need parent epic decisions and acceptance context for this phase | 1 |
| read-by | [agent:sase-1yx.8.1.6][5] | Need parent epic context and DECISIONS | 1 |
| read-by | [agent:sase-1yx.8.1.7][6] | Need parent epic scope and DECISIONS for phase sase-1yx.8.1.7 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.6/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.7/README.md

<!-- sase:referenced-by:end -->
