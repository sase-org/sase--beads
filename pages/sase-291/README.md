# Bead: sase-291 — Three New Project tests call the real gh command

[Bead Pages](../README.md) / sase-291

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-260.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.land/README.md) · **Size:** small
**Created:** 2026-12-30 08:20:28 EST

## Description

\## Bug

- **Location:** `tests/project_onboarding/test_cli_create.py, tests/ace/tui/modals/test_new_project_create_intent.py, tests/ace/tui/modals/test_new_project_source.py`

Put a fake `gh` first on PATH that logs its arguments and exits 1, then run
`tests/project_onboarding/test_cli_create.py`, `tests/project_onboarding/test_creation.py` and `tests/ace/tui/modals/test_new_project_*.py`. At 9e4cc6194d all 220 tests pass and the fake is called 11 times, by three tests:

- `test_cli_create.py::test_create_gate_option_allows_apply` (5 calls)
- `test_new_project_create_intent.py::test_plan_create_display_builds_mode_create_document` (5 calls)
- `test_new_project_source.py::test_unmount_cancels_owner_refresh_jobs`, in teardown (1 call: `gh repo view sase-org/forge`)

The first two run `gh repo license list`, `gh repo gitignore list`, and `gh api` for memberships, the org plan and teams.

**Root cause.** These tests reach `creation_form_has_field` or the create form without replacing `workspace_provider.describe_repo_creation`, so the installed sase-github plugin asks GitHub. The third test starts an owner probe that it does not replace. The calls were there before sase-260.1.

**Suggested fix.** Patch `describe_repo_creation` in the first two tests, as `test_new_project_create_support.py` does, and `probe_repo` in the third.


The tests depend on the network, the gh login and the GitHub rate limit. One of them took 50 seconds in a focused run (sase-260.1.2, note 1).

## Lineage

```mermaid
flowchart TD
    n0["sase-291: Three New Project tests call the real gh command [open]"]
```
