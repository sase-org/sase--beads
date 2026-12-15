# Bead: sase-186 — 3 wait-check tests fail since 9bd351b67: deferred\_unconfirmed summary field and confirmation pass double meta.json reads

[Bead Pages](../README.md) / sase-186

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17y.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17y.land/README.md) · **Size:** medium
**Created:** 2026-09-24 15:20:43 EDT · **Closed:** 2026-09-25 00:41:45 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-183][1] | Same 9bd351b67 commit; sase-183 fixed its mypy/rename half, these are the remaining test regressions |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-183/README.md

<!-- sase:links:end -->

## Description

Found by the sase-17y land agent at master 71736697d while verifying `just check` (after applying the sase-183 rename fix).

Three wait-check tests fail deterministically, and all pass at `9bd351b67^` (bisected in the same venv: 19 passed at `9bd351b67^` versus 3 failed at HEAD, once the sase-183 mypy/rename fix is applied):

- `tests/test_axe_chop_wait_checks.py::test_wait_checks_no_projects_dir_emits_noop_summary`: the summary line now reads `written=0 deferred_unconfirmed=0 reason=no_projects_dir`, but the test expects `written=0 reason=no_projects_dir`.
- `tests/test_axe_chop_wait_checks.py::test_multiple_waiting_dependencies_scan_artifacts_once`: `assert agent_meta_reads == 5` gets 10.
- `tests/test_axe_chop_incremental_scans.py::test_wait_checks_index_resolution_skips_filesystem_meta_reads`: `assert reads[0] == 0` gets 2.

ROOT CAUSE: 9bd351b67 (`fix(wait): confirm release membership before family handoff`, agent 0r1) added a `deferred_unconfirmed` summary field in `src/sase/scripts/sase_chop_wait_checks.py`. It also added a release-confirmation pass in `src/sase/core/wait_dependency_resolution/_confirmation.py`, which calls `fresh_index()` to rebuild the wait-dependency index. That rebuild re-reads agent meta.json files, so meta reads double, and the incremental index-resolution path now reads the filesystem. The commit did not update these tests.

FIX: decide whether the confirmation rebuild should reuse the already-built index or cached meta reads, since these tests pin a scan-once performance contract, or whether the tests should be updated for the new summary field and the intended extra confirmation reads. Fix the summary-text test either way.

---

\## CI failure

- **Node:** `tests/test_axe_chop_wait_checks.py::test_multiple_waiting_dependencies_scan_artifacts_once`

Deterministic: fails on every run at HEAD and passes on every run at 9bd351b67^ in the same venv. Assertion values (10 vs 5 meta reads; the new deferred_unconfirmed summary field) come straight from the 9bd351b67 code change.

## Notes

[2026-09-25T04:41:45Z · sase-18f.land] Fixed by 55936f429 (sase-18f.3): wait-check scan-once contracts restored through a run-scoped meta cache, the summary-text test updated for deferred_unconfirmed, and catalog_plans/block_render/extras routed through sase.core.time. tests/test_axe_chop_wait_checks.py, tests/test_axe_chop_incremental_scans.py and tests/test_timezone_display_guard.py pass at master ae34dba20 and in the full lane of sase tool run check 75a50498a073b91294abbb51b7db5b07. Verified by the sase-18f land agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-186: 3 wait-check tests fail since 9bd351b67: deferred_unconfirmed summary field and confirmation pass double meta.json reads [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0r2--1][1] | Need the related wait-check failure scope | 1 |
| read-by | [agent:0rd][2] | Check whether it covers the current ACE TUI mypy failures | 1 |
| read-by | [agent:sase-18f.3][3] | tests-core phase needs wait-check analysis | 1 |
| read-by | [agent:sase-18f.land][4] | Confirm close landed | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0r2.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0rd/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md

<!-- sase:referenced-by:end -->
