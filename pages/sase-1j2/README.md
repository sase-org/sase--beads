# Bead: sase-1j2 — Remote F fork launches a local agent: \_submit\_launch\_proc's 'Fork on ' display-name intercept never matches

[Bead Pages](../README.md) / sase-1j2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.46.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.final/README.md) · **Size:** small
**Created:** 2026-10-09 12:29:44 EDT

## Description

Found while consolidating research.46 (MacBook as main SASE TUI over remote agents); verified by code reading at sase `9fd8a081f4`. Root cause is precise: the remote-fork interception in `_submit_launch_proc` matches `display_name.startswith("Fork on ")`, but all callers prefix the display name with `launch `/`check launch `, so the branch is dead and the fork prompt launches locally. See the consolidated report's §2.1 #1.

---

\## Bug

- **Location:** `src/sase/ace/tui/actions/agent_workflow/_launch_procs.py:81-89 (_submit_launch_proc) vs callers _launch_submission.py:331, _launch_bulk.py:190, _fleet_dispatch_launches.py:89`

1. In the ACE Agents tab, select a remote fleet row (`fleet_origin_alias` set, e.g. an apollo agent) and press `F`.
2. `action_fork_agent` (`src/sase/ace/tui/actions/agents/_fork_actions.py:107-123`) opens a prompt bar with `display_name="Fork on <alias>"` and records `_pending_remote_fork_identity`.
3. Type a fork instruction and submit.
4. The launch reaches `_submit_launch_proc` (`src/sase/ace/tui/actions/agent_workflow/_launch_procs.py:81-89`), which only diverts to `_submit_remote_fork` when `display_name.startswith("Fork on ")`. But every caller passes a prefixed name: `_launch_submission.py:331` passes `f"launch {ctx.display_name}"`, `_launch_bulk.py:190` passes `f"launch {plan.display_name}"`, and `_fleet_dispatch_launches.py:89` passes `f"check launch {alias}"`. The intercept never fires.
5. Result: the fork instruction is submitted as a brand-new LOCAL agent on the controller, and `_pending_remote_fork_identity` is never cleared (it can hijack a later unrelated launch whose name happens to match).

The only test (`tests/ace/tui/test_remote_lifecycle_actions.py:153-159`) asserts the prompt bar opens and stops there, so the dead branch is untested.


Remote fork silently runs on the wrong machine. On a low-resource controller (the planned MacBook viewer) this launches a heavy local agent instead of an owner-side `lifecycle.fork`, with no error. Docs and three of five research reports describe remote fork as working. Fix: carry an explicit launch-context flag (not a display-name prefix) from the remote fork prompt bar to submission, clear the pending identity on cancel/submit, and add a test that drives the real prompt-bar submit path and asserts `_submit_remote_fork` is called and no local launch proc is created.

## References

- file:explicit:87467d2ad522ba85654cc600

## Lineage

```mermaid
flowchart TD
    n0["sase-1j2: Remote F fork launches a local agent: _submit_launch_proc's 'Fork on ' display-name intercept never matches [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Final detail check for top-ranked bug beads | 1 |
| read-by | [agent:research.8p.cld][2] | fact check remote agent limitations for blog | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.8p.cld/README.md

<!-- sase:referenced-by:end -->
