# Bead: sase-wb — test\_batch\_task\_type\_registry\_reflects\_each\_project\_cwd constructs InitPlan without its required 'actions' field

[Bead Pages](../README.md) / sase-wb

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-w2.4` · **Size:** small
**Created:** 2026-09-03 17:26:24 EDT · **Closed:** 2026-09-18 14:52:08 EDT

## Description

Discovered as a pre-existing failure while running just check/just test-scoped for unrelated plan 202609/v2_adoption_unwedges_v1.md; not caused by that plan's diff.

---

\## Bug

- **Location:** `tests/main/test_init_onboarding_all.py::test_batch_task_type_registry_reflects_each_project_cwd`

.venv/bin/python -m pytest tests/main/test_init_onboarding_all.py::test_batch_task_type_registry_reflects_each_project_cwd -x -q

The test's plan() callback returns InitPlan(command="memory", label="Memory", summary=""), but InitPlan now requires a positional 'actions' argument, so run_init_onboarding_all fails every project with 'InitPlan.__init__() missing 1 required positional argument: actions' and the test's exit_code==0 assertion fails (gets 1). The test fixture was not updated after InitPlan gained the required field. Fix: pass an actions value (e.g. an empty tuple/list, matching the current InitPlan contract) in the test's plan() callback.

## Lineage

```mermaid
flowchart TD
    n0["sase-wb: test_batch_task_type_registry_reflects_each_project_cwd constructs InitPlan without its required 'actions' field [closed]"]
```
