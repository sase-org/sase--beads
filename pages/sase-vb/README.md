# Bead: sase-vb — Index active tier keeps dead agents forever and starves windowed DONE rows

[Bead Pages](../README.md) / sase-vb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0fr--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0fr.md) · **Size:** large
**Created:** 2026-08-28 17:52:16 EDT · **Closed:** 2026-11-27 10:08:34 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-zd][1] | Both stem from finished ace-run artifact dirs that carry no done.json; sase-vb defers the terminalize/liveness design this task needs, and scopes itself to the windowed index budget math instead. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-zd/README.md

<!-- sase:links:end -->

## Description

The persistent agent artifact index treats a row as active whenever it has no done marker (`has_done_marker = 0` or `workflow_status` not in the terminal set). Agents that die without writing `done.json` stay in that tier forever.

Measured on this machine's `~/.sase/agent_artifact_index.sqlite` (10,426 rows) while diagnosing Agents-tab completed-row starvation (`plan:202608/agents_window_completed_starvation.md`):

- 3,180 rows match the active predicate
- 590 of those are not dismissed
- ACE's `_filter_dead_pids` later drops any non-terminal row whose PID is gone, so 588 windowed records normalize down to ~14 live agents

The windowed index read used to budget completed candidates as `requested_limit - active_candidates.len()`. With 590 active candidates against a 126 viewport, the completed budget saturated to 0 and the Agents tab showed no DONE history after a TUI restart.

This tale repairs the budget math without terminalizing those rows. Terminalizing rows that still carry `workflow_state.json` or a waiting marker needs its own liveness design; getting it wrong hides a live agent.

\## Bug

- **Location:** `crates/sase_core/src/agent_scan/index.rs` (`active_where` / `has_done_marker`)

Query the live index for rows with `has_done_marker = 0` (or `workflow_status` not terminal) whose runner PID is gone. On this host that is thousands of rows, hundreds of them still visible. A cached windowed `load_tiered_agents(..., requested_limit=126, index_freshness="cached")` then reports `active_candidate_count` in the hundreds against a two-digit viewport.

The Agents tab's first paint after `sase ace` restart lists only live rows plus DONE children hanging off them. Header counts, tribe summaries, and clan grouping are computed over that partial set until an unwindowed read arrives.

Do not "fix" this by widening `AgentsViewport` or making ACE's normal refresh unwindowed. The liveness rule must not hide a still-running agent.

---

\## Bug

- **Location:** `crates/sase_core/src/agent_scan/index.rs (active_where / has_done_marker)`

On a live ~/.sase/agent_artifact_index.sqlite, count rows with has_done_marker=0 (or non-terminal workflow_status) whose runner PID is gone. Cached load_tiered_agents(..., requested_limit=126, index_freshness='cached') then reports hundreds of active candidates against a two-digit viewport.

After sase ace restart, the Agents tab's first paint lists only live rows; header counts, tribe summaries, and clan grouping omit recent DONE agents until an unwindowed read arrives.

## Notes

[2026-11-27T15:08:34Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: sase-core 969096d0 (phase sase-1t3.12, closed done) added agent_scan/index/terminalization.rs. It terminalizes marker-free rows whose process is dead, using process/claim witnesses and a keyset cursor, which is the liveness design this bead deferred. The production pass cut running/no-done rows from 12,397 to 301 (bead note #2).

## +1 Evidence

> **+1** by `0it` · 2026-09-10 13:35:57 EDT
> **Observed since:** 2026-09-10 13:18:12 EDT
>
> Independent live reproduction while diagnosing stale remote fleet rows (2026-09-10): apollo's index has 4 active-tier rows with dead PIDs and no dismissal identity (2x workflow_status=running, 2x failed, all has_done_marker=0, from 2026-09-03), and athena's index has 635 non-dismissed active-predicate rows vs 1-6 actually live agents. The gateway fleet snapshot serves these active-tier leftovers to every enrolled viewer as agent rows (marked offline), so the tier leak is now fleet-visible, not just a local windowing problem. Epic plan proposal sase_plan_fleet_stale_remote_rows (child of sase-xe.16.11.7) covers the fleet-serving consequence; this bead's core active_where/has_done_marker liveness design remains the root fix.

> **+1** by `claude-code-interactive` · 2026-09-12 14:44:51 EDT
> **Observed since:** 2026-09-12 14:44:51 EDT
>
> Independent reproduction on apollo (2026-09-12): two force-killed %dispatch `#gh:sase` observer runs (dispatch-d3774de7..., dispatch-2d20796b...) were killed on 2026-09-10 via agents_kill with result force_killed after the 0.5s SIGTERM grace, so the runner never reached _handle_killed_iteration. Both kept workflow_state.json at status=running with no done.json, and their index rows stayed active for two days: has_workflow_state=1 excludes them from terminalize_stale_active_agent_artifact_index_rows candidate selection, so the 24h terminalizer never touched them. New impact beyond the Agents-tab window: the owner gateway's fleet catalog served them to athena's ACE as phantom remote rows (7-day recent-terminal window, history indefinitely) even though both were dismissed on the owner, and remote stops failed because dead rows advertise no lifecycle.stop. sase-core 84f9776 now honors the owner's dismissal for definitively dead records in the catalog; undismissed dead rows whose workflow_state is non-terminal still need the terminalize/liveness design this bead defers. The stale apollo artifacts were removed by hand.

## References

- [plan:202608/agents\_window\_completed\_starvation.md](https://github.com/sase-org/sase--plans/blob/main/202608/agents_window_completed_starvation.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-vb: Index active tier keeps dead agents forever and starves windowed DONE rows [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.grk][1] | Need details of high-evidence product and CI candidate task beads for impact ranking | 1 |
| read-by | [agent:research.3a.mus][2] | top-10 prioritization research | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.mus/README.md

<!-- sase:referenced-by:end -->
