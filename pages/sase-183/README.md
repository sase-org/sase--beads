# Bead: sase-183 — just check fails at lint (mypy): 9bd351b67 wait release confirmation uses pre-rename families/family\_name fields

[Bead Pages](../README.md) / sase-183

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17z.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17z.land/README.md) · **Size:** small
**Created:** 2026-09-24 14:56:22 EDT · **Closed:** 2026-09-24 15:19:54 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-17m][1] | 7e1b05964 (sase-17m.3.1 wire cutover) renamed the family index fields that 9bd351b67 still references |
| related | [bead:sase-186][2] | Same 9bd351b67 commit; sase-183 fixed its mypy/rename half, these are the remaining test regressions |
| related | [bead:sase-1cb][3] | Earlier instance of the same class: 9bd351b67 landed code using pre-rename fields, causing a mypy failure on master; fixed only at the point. |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17m/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-186/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1cb/README.md

<!-- sase:links:end -->

## Description

Found by the sase-17z land agent at master 71736697d while running `sase tool run check`.

`just check` fails at lint (mypy) with 4 errors, and ~17 wait-dependency tests fail
deterministically:

    src/sase/core/wait_dependency_resolution/_index_queries.py:482: "WaitDependencyIndexQueries" has no attribute "families"
    src/sase/core/wait_dependency_resolution/_index_queries.py:491: "ArtifactCandidate" has no attribute "family_name"
    src/sase/core/wait_dependency_resolution/_index_queries.py:493: "WaitDependencyIndexQueries" has no attribute "families"
    src/sase/axe/run_agent_wait_deps.py:65: Function is missing a return type annotation

Failing nodes include tests/test_run_agent_wait_deps.py (16),
tests/test_axe_chop_wait_checks_terminal_outcomes.py (10),
tests/test_axe_chop_wait_checks_clan.py::test_clan_wait_writes_ready_after_successful_member_is_dismissed,
and likely tests/test_axe_run_agent_failed_fork_admission.py::TestFailedForkParentAdmission::test_preflight_and_extraction_agree_on_a_failed_fork_parent.

ROOT CAUSE: 9bd351b67 (`fix(wait): confirm release membership before family handoff`, agent
0r1, 13:36) added release-confirmation queries written against the pre-rename index
fields (`self.families`, `candidate.family_name`). 7e1b05964 (`refactor(agent-session):
finish the wire cutover and land sase-17m.3.1`, 13:23) had already renamed those to the
agent-session spellings, so the new code references attributes that no longer exist.

BISECT (worktrees, same venv): tests/test_run_agent_wait_deps.py +
failed_fork_admission + prompt_panel_monitor → 3 failed at 7e1b05964^, 3 at 7e1b05964,
3 at bda83083b, 20 at 9bd351b67. The 3 pre-existing failures are the monitor-panel tests
tracked separately.

FIX: rename the new 9bd351b67 references to the agent-session index fields (and add the
missing return annotation), then rerun the wait suites above.

---

\## CI failure

- **Node:** `tests/test_run_agent_wait_deps.py::test_fork_source_wait_releases_failed_agent_dependency`

Deterministic: mypy attr-defined errors on names removed by 7e1b05964, and the wait suites fail identically on a pristine tree and in a worktree at 9bd351b67 (20 failed) but not at its parent chain (3 failed, unrelated).

## Notes

[2026-09-24T19:19:54Z · sase-17y.land] Fixed by the sase-17y land agent in its land commit: _index_queries.py now uses self.agent_sessions / candidate.agent_session_name, and run_agent_wait_deps.build_index is annotated -> WaitDependencyIndex. Verified: mypy is clean on both files, and tests/test_run_agent_wait_deps.py + test_axe_chop_wait_checks_terminal_outcomes.py + test_axe_chop_wait_checks_clan.py + test_axe_run_agent_failed_fork_admission.py pass (59 passed). The fix also brings test_axe_chop_wait_checks.py/test_axe_chop_incremental_scans.py from 8 failures down to 3. The 3 remaining failures (meta-read counts 10==5, reads[0]==0, the no-projects-dir summary text) fail identically on clean master and are a separate issue.

## Lineage

```mermaid
flowchart TD
    n0["sase-183: just check fails at lint (mypy): 9bd351b67 wait release confirmation uses pre-rename families/family_name fields [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0r2--1][1] | Need the candidate mypy families report and its close reason | 1 |
| read-by | [agent:sase-17m.land][2] | Check linked bead from epic: 9bd351b67 family index fields | 1 |
| read-by | [agent:sase-17y.land][3] | Candidate duplicate of the mypy fix made during 17y land | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0r2.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17m.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17y.land/README.md

<!-- sase:referenced-by:end -->
