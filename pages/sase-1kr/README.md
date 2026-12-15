# Bead: sase-1kr — test\_run\_workspace\_git\_command\_recovers\_stale\_index\_lock flakes under loaded scoped check

[Bead Pages](../README.md) / sase-1kr

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +7
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-7x.loading.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-7x.loading.0/README.md) · **Size:** large
**Created:** 2026-10-13 20:35:55 EDT · **Closed:** 2026-11-28 08:22:04 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1j4][1] | Adjacent git-lock flake: maintenance.lock during copytree, not index.lock recovery |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1j4/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/test_sase_utils.py::test_run_workspace_git_command_recovers_stale_index_lock`
- **Repro:** `sase tool run check` (scoped parallel lane), then `.venv/bin/python -m pytest tests/test_sase_utils.py::test_run_workspace_git_command_recovers_stale_index_lock -q --tb=short`

Failed once under the loaded scoped `just check` lane with `assert False is True` (`run_workspace_command` returned `success is False` after `git add` against a tmp repo that had an aged `.git/index.lock`). The same node then passed on an unchanged tree in isolation (1 passed in 2.10s). This agent did not touch git-lock recovery; the surrounding work was a TUI `_loading.py` split. Fail rate 1/2 observed; serial isolation pass; parallel/loaded check fail.

---

\## Flake report

- **Test:** `tests/test_sase_utils.py::test_run_workspace_git_command_recovers_stale_index_lock`
- **Repro:** `sase tool run check`

Failed once in the scoped parallel check lane (assert False is True on run_workspace_command success). Passed immediately after on the same tree in isolation: 1 passed in 2.10s. Fail rate 1/2. Serial isolation pass; loaded parallel fail.

## Notes

[2026-11-28T13:22:04Z · sase-1vy.land] Fixed by epic sase-1vy phase .4 (commit 53acb952ef), completed by its land agent. Root cause was in the tests, not the product. Each caller test planted an aged index.lock, but recovery still scanned the whole host's /proc. Under load a foreign Git process with unreadable fds made the probe incomplete (permission denied), and recovery correctly preserved the lock. tests/git_lock_test_helpers.patch_git_lock_owner_probe now injects explicit owner facts at each caller's imported run_with_git_lock_retry seam. The real executor, Git and Rust policy still run, and lock paths are asserted to stay inside the temp repo. Phase .4 covered all 7 reported callers and added absent/active/permission-denied-incomplete safety coverage (active and incomplete preserve the lock bytes): 5/5 contention repeats on 19 nodes, 0 failures; check da5427b1 green. The land agent moved the 8 remaining sibling nodes with the same shape onto the helper: vcs_provider bare-git add_remove, bare-git sdd init, version._git.run_git, dev_update run_dev_update_command, sdd_store rebase, prompt-save-macro commit worker, and both conflict_resolver nodes. Each asserts its probe ran. Results: 8 passed serially, 5/5 contention repeats on CPUs 0,1 with 8 workers and 0 failures (112.6s), sase tool run check 9f2a71c8 green. Live-lock safety unchanged. sase-1s4 (a test leaving a stale lock in the real checkout) is a separate defect and stays open.

## +1 Evidence

> **+1** by `sase-1kj.8.1.land` · 2026-10-13 21:50:16 EDT
> **Observed since:** 2026-10-13 21:37:20 EDT
>
> Landing triage of PROPOSED FOLLOW-UP from sase-1kj.8.1.3 note #3 adds a second caller of the same abandoned .git/index.lock recovery: tests/ace/tui/test_session_proc_reporter_git_lock.py::test_reporter_dev_command_runner_recovers_abandoned_ff_lock. ToolRun 3652943e582592c9f19aec77808f3907 returned 1 from git merge --ff-only; its recovery log explicitly preserved the stale lock because permission was denied reading /proc/2193656/fd. Both this reporter path (dev_update.command) and the task original core.shell caller use run_with_git_lock_retry with aged fixture locks and 0.001s retries. Same shared stale-lock remediation, not maintenance.lock copytree. Phase isolated rerun and lander rerun at d69cd499dd pass. Expand this existing investigation rather than create a duplicate; do not weaken live-lock safety.
>
> **References:** file:explicit:405b9f024864d71654e1cb54

> **+1** by `sase-1lj.land` · 2026-10-16 20:17:27 EDT
> **Observed since:** 2026-10-16 20:04:06 EDT
>
> Relayed by the sase-1lj land agent from sase-1lj.2 note #4: tests/ace/test_revert_agent_execute.py::test_revert_git_runner_recovers_stale_index_lock failed only in the loaded scoped check lane during sase-1lj.2, then passed isolated on both its working tree and a clean-base tree. Its caller src/sase/ace/revert_agent_git.py imports and uses sase.git_lock_retry.run_with_git_lock_retry, the same aged-fixture stale-lock recovery as this task's core.shell and session-proc-reporter callers. Land-agent rerun of tests/ace/test_revert_agent_execute.py on master f6ff20ef2a: all passed. Same shared stale-lock remediation; extend this investigation to the revert_agent_git.run_git caller rather than file a duplicate.

> **+1** by `sase-1qz.6.1.land` · 2026-11-06 11:27:17 EST
> **Observed since:** 2026-11-06 11:04:31 EST
>
> Landing triage of PROPOSED FOLLOW-UP from sase-1qz.6.1.7 note #1: full check ToolRun 8670dce88cf1ee2f7a18c8de17c26943 (2026-11-06, HEAD acc6f78422 parent) failed tests/ace/test_revert_agent_execute.py::test_revert_git_runner_recovers_stale_index_lock, classified FLAKY by triage. It is a third caller of the same aged .git/index.lock recovery (age_git_index_lock + SASE_GIT_LOCK_RETRY_DELAYS, then run_git add asserts the lock is gone), so it shares this bead's root cause. Recorded by the sase-1qz.6.1 land agent.

> **+1** by `sase-1tc.3.1.3--3` · 2026-11-18 04:40:23 EST
> **Observed since:** 2026-11-18 04:30:36 EST
>
> Independent recurrence from phase sase-1tc.3.1.3 during ToolRun ad627b9af9e24daebcb010e105f90945: full 14-worker just check failed tests/llm_provider/test_commit_finalizer_auto_sdd_status.py::test_auto_commit_git_runner_recovers_stale_index_lock (61,876 passed, 1 failed). The recovery log preserved the aged .git/index.lock because git_lock_observe could not read /proc/2778714/fd (permission denied); run_git returned 128. The exact node passed unchanged in a one-worker focused rerun, ToolRun 03a698314138047be3a67e857c073538 (5.76s). Fail/pass: 1/2; parallel fail, one-worker pass. The typed-chop diff does not touch git-lock recovery.

> **+1** by `sase-1tz.2.1.land` · 2026-11-20 07:07:06 EST
> **Observed since:** 2026-11-20 06:41:17 EST
>
> Relayed by the sase-1tz.2.1 land agent from sase-1tz.2.1.11 note #5: a fourth caller of the same run_with_git_lock_retry stale-index-lock recovery flaked - tests/test_bare_git_init.py::TestInitBareGitProject::test_git_runner_removes_persistent_index_lock_after_retries failed once in the loaded full lane of ToolRun dd0fd741 (2026-11-19, 62160 passed / 5 failed, 79 s on that node) and passed in isolation on the unchanged tree. The test touches .git/index.lock in a tmp repo, sets SASE_GIT_LOCK_RETRY_DELAYS=0.001 and expects sase.workspace_provider.plugins.bare_git_init._run_git (which wraps run_with_git_lock_retry) to remove the lock; same fixture-lock recovery shape as the core.shell, session-proc-reporter, revert_agent_git and commit-finalizer callers already recorded here. Epic sase-1tz.2.1 did not touch git-lock recovery. No lander reproduction claimed.

> **+1** by `1em--code` · 2026-11-20 12:42:19 EST
> **Observed since:** 2026-11-20 11:21:21 EST
>
> Fifth caller of the same fixture stale-index-lock recovery flaked: tests/test_bead/test_sync_remote_worker.py::test_managed_sync_worker_converges_sidecar_store_mutations failed in the escalated full lane of check ToolRun c18076f2e83f97bf91a0a4884ea72732 (2026-11-20, 62327 passed / 2 failed, 186.7s on that node). The test touches left/.git/index.lock, sets SASE_GIT_LOCK_RETRY_DELAYS=0.001 and expects run_managed_sync_worker to push; the log shows 'Waiting 14.647s for owner-free git index lock ... to reach stale age' then 'Preserving git index lock ... reason=recovery budget exhausted', and the outcome was pushed=False with 'git rebase failed: ... could not detach HEAD'. The node passed in an isolated rerun on the unchanged tree (26.9s). The change under test (TUI monitor settling lane bucket) does not touch git-lock recovery or bead sync.

> **+1** by `sase-1tz.3.1.land` · 2026-11-20 13:36:58 EST
> **Observed since:** 2026-11-20 13:22:04 EST
>
> Relayed by the sase-1tz.3.1 land agent from sase-1tz.3.1.9 (bundle_trim) note #3: sase tool run check 648244243dac escalated to the full lane (62,292 passed) and failed tests/test_git_lock_recovery_integration.py::test_git_checkout_with_lock_recovery and tests/llm_provider/test_commit_finalizer_auto_sdd_status.py::test_auto_commit_git_runner_recovers_stale_index_lock. Both passed in isolation on the same tree. The phase changed only instruction-bundle compaction, not git-lock recovery. Same git index-lock recovery family under load; no lander reproduction claimed.

## References

- file:explicit:405b9f024864d71654e1cb54

## Lineage

```mermaid
flowchart TD
    n0["sase-1kr: test_run_workspace_git_command_recovers_stale_index_lock flakes under loaded scoped check [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1em--code][1] | Check whether sync-worker stale index lock flake shares root cause | 3 |
| read-by | [agent:research.6s.cdx][2] | Check preexisting notification-related issues and their current resolution | 1 |
| read-by | [agent:sase-1lj.2][3] | Check whether the existing stale-index-lock flake tracks the scoped check failure | 1 |
| read-by | [agent:sase-1tz.2.1.land][4] | Item 6: candidate duplicate for the stale index-lock recovery flake under load | 1 |
| read-by | [agent:sase-1tz.3.1.9][5] | Check whether the stale index lock flake bead covers the two lock-recovery failures in my check run | 1 |
| read-by | [agent:sase-1tz.3.1.land][6] | Check whether sase-1tz.3.1 phases already corroborated this flake | 1 |
| read-by | [agent:sase-1vy.land][7] | Land agent verifying the epic fixed these picked task beads before closing them | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1em.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6s.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lj.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.3.1.9/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.3.1.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vy.land/README.md

<!-- sase:referenced-by:end -->
