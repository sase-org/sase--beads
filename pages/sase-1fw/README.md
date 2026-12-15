# Bead: sase-1fw — Move $ hook reset and accept-then-mail into durable patch settlement

[Bead Pages](../README.md) / sase-1fw

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0vz.f0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0vz.f0.md) · **Size:** large
**Created:** 2026-10-04 08:50:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [plan:202610/restart_pending_completion_callbacks.md][1] | out-of-scope domain follow-up from the TUI restart-callback wait |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/restart_pending_completion_callbacks.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/ace/tui/actions/sync.py`, `src/sase/ace/tui/actions/_base_patch.py`, `src/sase/ace/tui/actions/proposal_rebase.py`; `reset_dollar_hooks` is never called from CLI `sase patch sync` or from durable patch settlement.

`$` hook reset after TUI sync, reword, and add-tag, and the accept-then-mail chain, run only from in-memory `ProcCallbackConfig.on_complete` handlers. Those callbacks are dropped when the user quits, the TUI crashes mid-operation, or the operation outlives the 60-second update-restart deadline. Repo search on 2026-10-04 found every `reset_dollar_hooks` caller in those TUI callbacks; sase-core has no matching settlement. CLI `sase patch sync` therefore also leaves `$` hooks with stale verdicts after content changes.

This is a domain settlement fix. It may belong in `sase-core` so CLI, TUI, and crash recovery share one path. Do not fold it into the TUI restart-callback wait.

\## Repro

1. Start ACE, run Patch sync / reword / add-tag (or accept with mark-ready-to-mail) so a durable proc is in flight.
2. Quit ACE, crash it, or wait out a 60-second update restart while the proc is still running.
3. After the durable operation finishes, `$` hooks still hold pre-change verdicts. Accept-then-mail never runs.
4. Independently: `sase patch sync` from the CLI never calls `reset_dollar_hooks` even on success.

\## Impact

Stale `$` hook verdicts after patch content has changed. Accept-with-mail never chains `action_mail()` unless the originating TUI stays alive through completion.

---

\## Bug

- **Location:** `src/sase/ace/tui/actions/sync.py, _base_patch.py, proposal_rebase.py; CLI sase patch sync; durable patch settlement`

Quit/crash/deadline-expire ACE during TUI sync/reword/tag/accept-mail, or run CLI sase patch sync; $ hooks stay stale and mail never chains

Stale $ hook verdicts after patch content changes; accept-then-mail only runs if the originating TUI stays alive

## +1 Evidence

> **+1** by `0vz.f0--2` · 2026-10-04 09:40:29 EDT
> **Observed since:** 2026-10-04 09:34:11 EDT
>
> Independent confirmation after implementing the TUI restart-callback wait (plan:202610/restart_pending_completion_callbacks.md) on workspace sase_13. Repo search still finds production reset_dollar_hooks callers only in src/sase/ace/tui/actions/sync.py and _base_patch.py on_complete handlers; tests/ace/tui/test_update_restart.py uses a sentinel for that callback. CLI sase patch sync and durable settlement still have no caller. This restart wait preserves in-memory callbacks for live TUI follow-up and does not move settlement.

## References

- [plan:202610/restart\_pending\_completion\_callbacks.md](https://github.com/sase-org/sase--plans/blob/main/202610/restart_pending_completion_callbacks.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1fw: Move $ hook reset and accept-then-mail into durable patch settlement [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.cdx][1] | Compare data-integrity and systemic throughput alternatives against the priority shortlist | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md

<!-- sase:referenced-by:end -->
