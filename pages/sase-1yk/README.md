# Bead: sase-1yk — Copied process-liveness checks report PID 0 as alive and another user's process as dead

[Bead Pages](../README.md) / sase-1yk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6p.plan--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6p.plan.md) · **Size:** large
**Created:** 2026-12-14 18:41:49 EST

## Description

"Is this process still running?" has about 13-20 private implementations, and the report counts 12 more helpers that signal process groups. They give different answers for the same PID.

Two behaviors are wrong:

- **PID 0 looks alive.** `os.kill(0, 0)` signals the caller's own process group, so it always succeeds. Without a `pid <= 0` guard, corrupt or missing metadata that reads as 0 never counts as dead.
- **A live process owned by another user looks dead.** `os.kill` raises PermissionError for it, and two helpers treat that as "not running".

`ace/tui/bgcmd.py:_is_process_running` also calls `os.waitpid` inside the query. That can reap a child another part of the process is waiting for.

Correction to the report: it names `ace/hooks/processes.py:is_process_running` as the PID 0 bug. That helper has no guard, but on Linux it returns False for 0, because `/proc/0` is missing and its `ps` fallback finds nothing. It returns True only when `ps` itself fails. macOS was not checked. The helpers listed in the repro are the ones that really misreport 0.

Put one liveness check and one group-signal helper next to `core/process_identity.py`, with the guard, the PermissionError rule, and zombie detection. Keep the checks that compare a process start identity as they are: they guard against PID reuse, which a plain liveness check cannot.

When this family lands, add its retired names to `RETIRED_NAMES` in `tools/check_shared_utilities`, so new copies fail `just lint`. Reserve a name only if no legitimate helper shares it; otherwise match the function shape.

Background, counts, and proposed homes: research:202612/thirteen_is_relative_to_helpers/thirteen_is_relative_to_helpers__final.md, Part 3. The counts marked "report" come from it at sase e563d84c4a.

---

\## Bug

- **Location:** `src/sase/ace/tui/bgcmd.py:_is_process_running, src/sase/file_hooks/runner.py:_pid_is_alive, and the helpers listed in the repro`

Called every one-argument signal-0 helper in `src/` with PID 0 and PID 1 as a non-root Linux user, on 534c897997 (+ the path-containment cleanup).

Report PID 0 as alive: `ace/tui/bgcmd.py:_is_process_running`, `agent/_staged_handoff_admission.py:_pid_exists`, `agent/_user_kill_tree.py:_pid_exists`, `agent/launch_admission.py:_pid_is_running`, `agent/launch_condition_runtime.py:_pid_is_running`, `agents_sync/_git_sync_ops_lock.py:_holder_pid_alive`, `core/code_swap_epoch.py:_pid_alive`, `service/host_registry.py:_pid_exists`, `sudo/execution_attempts.py:pid_is_running`, `tool/starter.py:_pid_live`, `workspace_provider/_ownership_claims.py:_pid_is_alive`.

Report PID 1 (live, owned by root) as dead: `ace/tui/bgcmd.py:_is_process_running` and `file_hooks/runner.py:_pid_is_alive`.

`workspace_provider/` disagrees with itself: `_ownership_claims.py` says PID 0 is alive and `occupancy_conflicts.py` says it is not.


A corrupt PID of 0 can hold a claim, lock, or slot forever, and work whose owner runs as another user can be treated as abandoned.

## References

- research:202612/thirteen\_is\_relative\_to\_helpers/thirteen\_is\_relative\_to\_helpers\_\_final.md

## Lineage

```mermaid
flowchart TD
    n0["sase-1yk: Copied process-liveness checks report PID 0 as alive and another user's process as dead [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6p.plan--code][1] | Verify the filed bead renders correctly | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6p.plan.md

<!-- sase:referenced-by:end -->
