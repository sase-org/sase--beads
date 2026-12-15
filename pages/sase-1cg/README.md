# Bead: sase-1cg — TUI restart still drops an open prompt draft when the pre-restart stash write fails

[Bead Pages](../README.md) / sase-1cg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ca.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ca.land.md) · **Size:** small
**Created:** 2026-09-28 19:18:59 EDT · **Closed:** 2026-12-12 21:48:38 EST

## Description

\## Bug

- **Location:** `src/sase/ace/tui/actions/axe.py:_restart_tui`

`src/sase/ace/tui/actions/axe.py::_restart_tui` calls `_stash_prompt_bar_before_restart()`. That wrapper (in `_prompt_bar_stash.py`) collapses the `None` ("draft existed but the stash write failed") returned by `_stash_prompt_bar_before_exit(source="restart")` into `False`. `_restart_tui` then sets `_quit_draft_stash_attempted = True` unconditionally and calls `_request_controlled_exit()`. The quit-path guard `_stash_quit_draft_or_cancel` (added by sase-1ca.5) therefore returns `True` without retrying, and the TUI restarts.

Repro: in a sandboxed SASE_HOME, make `prompt_stash.jsonl` unwritable (for example replace it with a directory, or hold the stash lock past the timeout). Open the prompt bar and type a draft, then trigger a TUI restart (the restart action or restart-with-axe from the quit/restart confirm). The stash write fails, only `log.exception` records it, and the restart proceeds, discarding the draft.

The quit paths (sase-1ca.5) cancel the exit and toast in this case. Restart should do the same: treat `None` as "cancel the restart and toast". Run the stash before `exit_action` is set and before the stall watchdog stops, so a cancelled restart leaves the TUI fully live.


When a stash write fails (disk full, lock timeout, permissions), a TUI restart silently loses an open prompt draft. Quitting was fixed for this by epic sase-1ca, so restart is now the only explicit exit path that can still drop a draft.

## Notes

[2026-12-13T02:48:38Z · sase-1xe.land] Phase 9, 1471ad454f, plus gap 3 here: a failed save cancels the restart and keeps the draft

## Lineage

```mermaid
flowchart TD
    n0["sase-1cg: TUI restart still drops an open prompt draft when the pre-restart stash write fails [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.cdx][1] | Independently assess high-impact task candidates and current evidence | 2 |
| read-by | [agent:research.4a.cdx][2] | Confirm shortlist state and unchanged urgency at prioritization time | 3 |
| read-by | [agent:research.4a.final][3] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:research.6j.cdx][4] | Confirm the final ten ranked bug tasks remain unfinished before publication | 2 |
| read-by | [agent:research.6j.cld][5] | Evaluating bug task beads for ranked fix list | 1 |
| read-by | [agent:sase-1xe.9][6] | need bug bead details for restart_draft phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.9/README.md

<!-- sase:referenced-by:end -->
