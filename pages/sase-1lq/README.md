# Bead: sase-1lq — axe retry tests leak os.chdir(ctx.workspace\_dir) into the pytest process, leaving later tests in a \<deleted\> cwd

[Bead Pages](../README.md) / sase-1lq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lh.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.land.md) · **Size:** small
**Created:** 2026-10-16 16:33:35 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j7][1] | sase-j7 targets process-global state leaking between tests; a leaked cwd is in that class and its leak detector may be extended to catch it |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md

<!-- sase:links:end -->

## Description

Tests that drive the axe retry path leave the pytest process in a different working directory. `src/sase/axe/run_agent_exec_retry.py` calls `os.chdir(ctx.workspace_dir)` at lines 60, 453, and 496. Tests exercising it never restore the cwd, and the temporary workspace is then deleted. Pytest warns `RuntimeWarning: <test> changed the process working directory`, and later tests run with a `<deleted>` cwd.

Evidence: CI Telemetry run 38936218963 (coverage-contexts, Python 3.12, 2026-10-16) emits the warning for
- tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_snapshots_failed_attempt
- tests/test_axe_run_agent_failed_fork_admission.py::TestFailedForkParentAdmission::test_runner_admits_and_claims_real_workspace_for_failed_fork_parent

The epic sase-1lh plan listed this as a known non-blocker for its lander to triage.

Impact: process-global state leaking between tests. Any later test on the same xdist worker that resolves relative paths, or calls `os.getcwd()`, runs against a deleted directory. This is the leak class sase-j7 targets.

Fix direction: tests that reach these call sites should use `monkeypatch.chdir` or a cwd-restoring fixture. Alternatively, inject or patch the chdir seam. Prefer making the production code testable over a blanket conftest reset.

---

\## Bug

- **Location:** `src/sase/axe/run_agent_exec_retry.py:60,453,496 (os.chdir(ctx.workspace_dir)); tests/axe/test_run_agent_exec_attempts_integration.py; tests/test_axe_run_agent_failed_fork_admission.py`

Run .venv/bin/pytest -W error::RuntimeWarning tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_snapshots_failed_attempt, or see the 'changed the process working directory' RuntimeWarning in CI Telemetry run 38936218963 coverage-contexts.

Later tests on the same worker inherit a deleted cwd; a latent order-dependent flake source.

## Lineage

```mermaid
flowchart TD
    n0["sase-1lq: axe retry tests leak os.chdir(ctx.workspace_dir) into the pytest process, leaving later tests in a &lt;deleted&gt; cwd [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1s7.5--1][1] | Need whether axe chdir leak owns the test-cost leak-detector red | 1 |
| read-by | [agent:sase-1s7.5--2][1] | Need whether cwd/chdir leaks already have an owner before fixing test-cost poisonings | 1 |
| read-by | [agent:sase-1s7.5--3][1] | Need leak-detector owner status before fixing Telemetry poisonings | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1s7.5.md

<!-- sase:referenced-by:end -->
