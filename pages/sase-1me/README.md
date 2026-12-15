# Bead: sase-1me — Defer workspace claim release out of the SIGTERM handler

[Bead Pages](../README.md) / sase-1me

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.114--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.114.md) · **Size:** medium
**Created:** 2026-10-17 15:29:29 EDT

## Description

The SIGTERM callback in install_workspace_release_sigterm_handler calls release_workspace and clear_occupant_record synchronously. release_workspace enters patch_lock(project_file), whose flock retry loop has a 30-second timeout. Repro: deliver SIGTERM while the runner main thread holds the same project patch lock; the Python handler re-enters release_workspace and cannot return to let the original lock scope unwind, so it waits for the timeout. The callback then clears the occupant record even if release_workspace failed, while the RUNNING claim may remain. Move claim release to normal runner control flow while preserving prompt release and handoff behavior.

---

\## Bug

- **Location:** `src/sase/axe/run_agent_runner_signals.py::install_workspace_release_sigterm_handler._release_workspace_claim`

Deliver SIGTERM while the runner main thread holds patch_lock(project_file); observe the synchronous signal callback re-enter release_workspace and wait for the lock timeout before the original critical section can unwind.

An agent kill can stall shutdown for up to the workspace lock timeout and leave the RUNNING claim inconsistent with the cleared occupant marker.

## References

- [plan:202610/kill\_safe\_sigterm\_handler.md](https://github.com/sase-org/sase--plans/blob/main/202610/kill_safe_sigterm_handler.md)
- file:explicit:0fd35b4464fadd87cc0fedbe

## Lineage

```mermaid
flowchart TD
    n0["sase-1me: Defer workspace claim release out of the SIGTERM handler [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:114--code][1] | Verify the recorded SIGTERM lock follow-up before finalizing this implementation | 1 |
| read-by | [agent:research.6j.cdx][2] | Compare other high-impact failures and distinguish bugs from design proposals | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.114.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md

<!-- sase:referenced-by:end -->
