# Bead: sase-1yx.6.1.12.1 — Prove Bob enforcement with real SASE and a fixture vault

[Bead Pages](../README.md) / [sase-1yx.6.1.12](sase-1yx.6.1.12.md) / sase-1yx.6.1.12.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6.1.12](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.md) · **Assignee:** `sase-1yx.6.1.12.1.land`
**Created:** 2026-12-17 01:03:42 EST
**Plan:** [202612/bob\_enforcement\_exit\_proofs.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_enforcement_exit_proofs.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_enforcement_exit_proofs.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_enforcement_exit_proofs.md

<!-- sase:links:end -->

## Description

Exercise the installed bridge against source SASE and a real debug Bob. Show that close requires a return, failed finalizers never produce Review, replay launches each request once, and redo preserves history without leaking text.

## Notes

[2026-12-17T12:26:18Z · sase-1yx.6.1.12.1.land] Follow-up triage of all five proposals via /sase_new_task. The tick.py:205 unused-ignore reports from sase-1yx.6.1.12.1.1 #1 and sase-1yx.6.1.12.1.3 #1 are resolved by 9c7c999, confirmed by clean mypy on 37 files. No task. Coverage from sase-1yx.6.1.12.1.3 #2 and sase-1yx.6.1.12.1.6 #1 is one issue. I attached it to active owner sase-1yx.6.1, whose phase .11 commit b77e738 took the ordinary suite from 90.76% at c6887e6 to 89.29% before these proofs. Current f15230d gives 89.32%, lint and 782 tests passed, 36 skipped, check 1d18775c7b62d24cd0aad0f47ff6f127 exited 1 only on coverage. No duplicate. The Bob CLI TookSettleInput report from sase-1yx.6.1.12.1.6 #2 was fixed upstream at 8fa4f09c. Locked debug build and all 36 e2e passed there. No task. No child NO COMMIT notes. Missing real failure notification traced to cbbaa35 and reported on sase-1yx, included in proof repair.

[2026-12-17T12:26:50Z · sase-1yx.6.1.12.1.land] Landing verification before repair: reviewed all six phase descriptions, notes and all 12 changes. SASE 0eee8fb87b to a83f10217f and core 744ecb78 to 4d19cad6 contain only the paired host wire fixes with matching pin. Bridge b77e738 to f15230d contains nine proof and repair commits only. Bob CLI 39a923f3 to 8fa4f09c changed capture/highlights, and bob-plugins 35742376 to ff0edb9b also changed URI handling in 334b6dde. No overlapping change to integrate. Source-backed just e2e 36 passed on current locked debug Bob. 11 host lookup tests and 22 Agent Card tests passed, npm test and docs:check passed. Verified close refusals and acceptance after return, terminal Failed vs Review and legacy behavior, one submit each in two interrupted applies, two redo generations with lineage and one task link. Verified pending drain 1 to 0, unsubmitted 0, rollback one consumed and one revoked, unresolved reservation fenced. Remaining blockers: no real failure notice despite a ledger claim, inadequate transient-state checks, no actual same-request grant replay, comparison before admission, privacy reservation table empty and broad marker allowances. One tale will finish and close.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.12.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.1.land.md) | [sase-1yx.6.1.12.1](sase-1yx.6.1.12.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@689f612`](https://github.com/bobs-org/sase-bob/commit/689f612f3990a125332d7dc27d7868bf06207242) | test(e2e): harden Bob enforcement proofs for failure, replay and privacy | [sase-1yx.6.1.12.1](sase-1yx.6.1.12.1.md) | 2026-12-17 07:47:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.12.1.1][1] | Need the governing epic decisions and design context | 1 |
| read-by | [agent:sase-1yx.6.1.12.1.3][2] | Need parent epic DECISIONS, design file, and which phases already landed | 2 |
| read-by | [agent:sase-1yx.6.1.12.1.4--1][3] | Need governing decisions for completion phase | 1 |
| read-by | [agent:sase-1yx.6.1.12.1.6][4] | Need parent DECISIONS and prior phase notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.12.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.12.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.1.4.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.12.1.6/README.md

<!-- sase:referenced-by:end -->
