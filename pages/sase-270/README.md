# Bead: sase-270 — sase-core: a busy .git/config lock is not retried, so two launches at once can fail

[Bead Pages](../README.md) / sase-270

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.8.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.land/README.md) · **Size:** small
**Created:** 2026-12-28 21:42:32 EST

## Description

Every launch in a Git project writes two settings to the shared primary checkout (`configure_primary_for_sharing`). If two launches do that at the same moment, one fails with:

    error: could not lock config file .git/config: File exists

`run_git` already goes through the shared lock retry, but the retry does not recognize this failure. `git config` exits 255 and says "could not lock config file", while `classify_git_lock_failure` in sase-core accepts only exit 1 or 128 with the words "unable to create ... .lock". The unit test `other_lock_is_retryable_but_never_deleted` uses the wording for `config.lock` that `git config` does not print.

Seen four times in the reboot end-to-end tests, each time in `launch_prompts`, on `gc.pruneExpire` and on `sase.workspaceGitObjectsSource`. The tests passed when rerun on the same tree. Reported by sase-252.1.8.1.3 (note 3), .4 (note 3), .5 (note 1) and .7 (note 1), with check runs b5f181da228e8fe86d6f8c891e482416 and 35e73557090deb68c9c4f8819c1fb45d.

Suggested fix: classify exit 255 with "could not lock config file" as `other_lock` in sase-core, which is retried and never deleted. Use the real message in the test. Then move sase's core pin. It would also help to skip the write in `configure_primary_for_sharing` when the value is already right.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/git_lock/classify.rs::classify_git_lock_failure; src/sase/workspace_provider/_git_objects_git.py::configure_primary_for_sharing`

In a Git repository run: touch .git/config.lock; git config --local gc.pruneExpire never. Git prints 'error: could not lock config file .git/config: File exists' and exits 255. classify_git_lock_failure returns not_lock (unretryable_exit) for that, so run_git fails at once.

Launching two agents of one project at the same moment can fail one of them. It also makes the reboot end-to-end tests flaky.

## Lineage

```mermaid
flowchart TD
    n0["sase-270: sase-core: a busy .git/config lock is not retried, so two launches at once can fail [open]"]
```
