# Bead: sase-1u2 — Interleaving tests/test\_autonomy\_roles.py between tests/test\_bead files hides tests/test\_bead/conftest.py fixtures

[Bead Pages](../README.md) / sase-1u2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tc.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tc.land.md) · **Size:** large
**Created:** 2026-11-19 15:33:56 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1tc.4][1] | Proposing phase; recorded the original clean-base reproduction in note #3 |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1tc/sase-1tc.4.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1tc.4 note #3 (PROPOSED FOLLOW-UP); triaged by sase-1tc.land.

Passing these three files to pytest in exactly this order makes every test in the
trailing tests/test_bead file error with `fixture 'conn' not found`, i.e. none of the
tests/test_bead/conftest.py fixtures (conn, project, project_dir, nested_store, ...)
are visible to it:

    pytest -p no:xdist tests/test_bead/test_work_epic_plan.py tests/test_autonomy_roles.py tests/test_bead/test_db.py

Each file passes alone and in other orders, and grouping test_bead files together
stays green. Evidence:
- sase-1tc.4 reproduced it on clean base 150fce3735 in a separate worktree, so it
  predates (and is unrelated to) the beads.db mirror retirement in epic sase-1tc.
- sase-1tc.land independently reproduced it at master afb070580a: 43 x
  `E fixture 'conn' not found` for tests/test_bead/test_db.py in that order (other
  errors in that run were an unbuilt local sase_core_rs and are unrelated).

Root cause is unproven. Suspects: conftest registration when a sibling top-level test
module is collected between two files of the same package (rootdir/import-mode or a
custom collection hook in tests/conftest.py), or test_autonomy_roles.py importing a
module that shadows tests/test_bead/conftest.py. Impact: diff-scoped lanes
(`just test-scoped`) select files in arbitrary order, so a selection that interleaves
these files reports dozens of spurious errors that look like real regressions.
Do not add skips/xfails or reorder selection to hide it; fix fixture visibility.

---

\## Bug

- **Location:** `tests/test_bead/conftest.py fixtures (conn) vs tests/test_autonomy_roles.py collection order`

pytest -p no:xdist tests/test_bead/test_work_epic_plan.py tests/test_autonomy_roles.py tests/test_bead/test_db.py  -> test_db.py: fixture 'conn' not found (43x)

Diff-scoped test lanes that interleave these files report dozens of spurious fixture errors that look like regressions.

## Lineage

```mermaid
flowchart TD
    n0["sase-1u2: Interleaving tests/test_autonomy_roles.py between tests/test_bead files hides tests/test_bead/conftest.py fixtures [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1l5][1] | Open %auto follow-ups for status report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1l5/README.md

<!-- sase:referenced-by:end -->
