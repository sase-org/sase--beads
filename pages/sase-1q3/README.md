# Bead: sase-1q3 — Pytest inherits SASE\_MODEL\_OVERRIDE and fails seven model/provenance assertions

[Bead Pages](../README.md) / sase-1q3

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1pj.5.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pj.5.1.land.md) · **Size:** small
**Created:** 2026-10-30 13:38:07 EDT · **Closed:** 2026-11-17 11:03:58 EST

## Description

At clean sase c9a65d1a58, SASE_MODEL_OVERRIDE=sonnet .venv/bin/pytest -q tests/test_workflow_executor.py::TestShouldHitl tests/main/test_init_skills_deploy.py tests/test_bead/test_sync_checkpoint.py tests/test_commit_workflow_publication_outcomes.py produces 7 failed / 44 passed. Two workflow assertions see sonnet instead of their fixture model; three skills-deploy, one bead checkpoint, and one commit-publication assertion receive an extra SASE_MODEL=claude/sonnet trailer. tests/_conftest_environment.py::_clear_agent_env_vars scrubs SASE_AGENT* and SASE_MODEL_ALIAS_OVERRIDES but omits SASE_MODEL_OVERRIDE. Add that ambient override to test isolation while preserving explicit per-test overrides and add a focused isolation regression. This is independent of monitor staging. sase-1pg is not a duplicate: it fixed a fake Popen capturing unrelated git subprocesses; that task remains closed. No active epic has a credible causal link; sase-j7 covers inter-test state leaks rather than this ambient input omission.

---

\## CI failure

- **Node:** `tests/test_workflow_executor.py::TestShouldHitl::test_inherited_model_override_beats_step_model_directive`

The ambient override deterministically selects sonnet and adds a model trailer; the seven nodes match proposing phase evidence. Clearing only SASE_MODEL_OVERRIDE provides the control run.

## Notes

[2026-10-30T17:38:53Z · sase-1pj.5.1.land] Control run on unchanged c9a65d1a58 with env -u SASE_MODEL_OVERRIDE and the same four pytest selectors: 51 passed in 8.59s. Override run: 7 failed / 44 passed in 12.49s. This isolates the missing ambient-variable scrub.

[2026-11-17T16:03:58Z · 1dg] Backlog triage: fixed by 394ff93ff5 (2026-11-04) "test(pytest): isolate per-test SASE homes", which adds SASE_MODEL_OVERRIDE to the scrub set; the affected tests pass with SASE_MODEL_OVERRIDE=sonnet at HEAD.

## Lineage

```mermaid
flowchart TD
    n0["sase-1q3: Pytest inherits SASE_MODEL_OVERRIDE and fails seven model/provenance assertions [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.grk][1] | Need leftover high-priority seeds named by epic 5 and the unapproved epic 6 draft | 1 |
| read-by | [agent:research.3a.cdx][2] | Check dependencies, active epic coverage, and alternatives to the leading task candidates | 2 |
| read-by | [agent:research.3a.cld][3] | Final validation of a top-10 ranked task bead before writing the research report | 1 |
| read-by | [agent:research.3a.gem][4] | Detailed candidate evaluation for top 10 task beads | 1 |
| read-by | [agent:sase-1pj.5.1.land][5] | Confirm status of follow-up dispositions recorded by the prior sase-1pj.5.1 lander | 1 |
| read-by | [agent:sase-1qt.land--4][6] | Refresh epic 6 ranking against current open tasks | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.gem/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pj.5.1.land.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md

<!-- sase:referenced-by:end -->
