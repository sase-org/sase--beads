# Bead: sase-1cc — Published agents-sidecar run state freezes mid-run: 8,659 of 15,457 records still say active/waiting days after the runs ended

[Bead Pages](../README.md) / sase-1cc

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.m.cld` · **Size:** large
**Created:** 2026-09-28 18:56:01 EDT · **Closed:** 2026-11-01 14:23:09 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-10x][1] | same hood-publication pipeline; manifest outage blocked republication in September but does not explain July-August staleness |
| related | [bead:sase-11n][2] | sidecar hood/manifest growth; a periodic reconciliation fix changes publication volume |
| related | [bead:sase-1fm][3] | Published run-state staleness predates this outage; recovery here restores publication but does not add terminal-state refresh triggers. |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-10x/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-11n/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1fm/README.md

<!-- sase:links:end -->

## Description

Published agent run state in the agents sidecar freezes at whatever state the run had when its hood was last published, which is usually mid-run.

Measured 2026-09-28 on apollo against `~/.sase/projects/gh_sase-org__sase/repos/agents` (clone HEAD 2026-09-28):

- 15,457 `agents/*/state.json` records (athena 14,306, apollo 836, kellys_mbp 315).
- States: active 7,631, completed 4,600, failed 1,391, waiting 1,109, dismissed 726.
- 8,659 records say `active`/`waiting` although `started_at` is more than 2 days old. Example: `agents/bbugyi200.athena.zz--plan/state.json` has said `active`, `finished_at: null`, since 2026-08-13.
- Stale share by start month: 2026-05 0%, 2026-06 0%, 2026-07 54%, 2026-08 70%, 2026-09 62%. It is structural and started in July. It predates the September manifest outage (sase-10x / sase-11o) and persists after athena's manifest resumed updating on 2026-09-25.

Likely cause (docs/agents_sidecar.md "Scope and reconciliation", lines ~178-199 and ~310-335):

- Targeted publication runs at commit time and snapshots the committing agent's whole top-level hood, including siblings that are still running. The committer itself is also still active.
- Terminal state is refreshed only by a later commit in the same hood or by an explicit `sase agent sync` or the Updates-pane `a` action.
- Nothing schedules that full reconciliation, and nothing republishes a hood when its runs finish.

Fix options, not yet decided:

1. Republish the hood, or enqueue a publication-outbox request, when a run in a hood with at least one commit reaches a terminal state, e.g. from the finalizer or the done marker.
2. A routine job that runs full reconciliation at a low cadence.
3. Either one plus a one-time backfill across owners.

Readers should also treat a non-terminal published state older than its publish time as "as of publish", never as live.

---

\## Bug

- **Location:** `src/sase/agents_sync/ (targeted hood publication + sase agent sync reconciliation); ~/.sase/projects/<key>/repos/agents/agents/*/state.json`

In the local agents clone, count agents/*/state.json whose state is active or waiting and whose started_at is more than 2 days old. On apollo, sase project, 2026-09-28: 8,659 of 15,457. Spot check: agents/bbugyi200.athena.zz--plan/state.json.

Published agent and hood pages, @agent: resolution metadata, and any future Agents-tab or CLI reader of published history show runs from July to September as still running. This blocks showing published history in the TUI without an 'as of publish' caveat.

## Notes

[2026-11-01T19:23:09Z · sase-1pu.land] Fixed by epic sase-1pu phase sase-1pu.5, through child epics sase-1pu.5.1 and sase-1pu.5.1.5. Python commits: 1d1c46262a, 5c14ac6a54, b1618348d4, a0b00da79b, 0547d23ce3, plus 86bec79ca4 and the module split cf68c745f1. Rust policy: sase-core 7de361cc and dc5383f6. Hood publishers now preserve verified terminal state. sase agent sync --repair-states gives a bounded preview/apply repair over exact-run observations: it never regresses a newer snapshot, keeps live runs live, and leaves identity conflicts unresolved. The agent_state_refresh job (five-minute checks cadence, 90s budget, durable cursor and backoff) converges published runs without another commit. The owner-local backfill runbook is in docs/contribute/agents-sidecar-sync.md. Historical rows converge owner-locally; there was no fleet purge. Evidence: the sase-1pu lander reran 422 publication repair, preservation, production identity/dismissal/window, state-refresh, chop, marker-audit, and completion tests on master 0547d23ce3: all passed. The sub-lander's check e1f6b07a showed 59580 passed and one sudo-ledger flake already tracked as sase-1oy.

## +1 Evidence

> **+1** by `research.m.final` · 2026-09-28 19:17:30 EDT
> **Observed since:** 2026-09-28 19:01:38 EDT
>
> Independent measurement from the authoritative hood snapshots (users/*/machines/*/hoods/*/snapshot.json, 2,451 files, 14,734 runs) rather than agents/*/state.json, same apollo clone (HEAD d799f267, 2026-09-28 23:02Z): 8,238 runs are active (7,527) or waiting (711), and every one of them started >= 2 days ago (athena 8,081, apollo 138, kellys_mbp 19), so 100% of non-terminal published states are stale. Impact beyond the pages: any Agents-tab history reader cannot label published non-terminal state as live or 'snapshot active' until this is fixed. Also seen: 903 runs use compact YYYYmmddHHMMSS started_at instead of ISO-8601.

## References

- file:explicit:f9e52342278010d649b3e9e6

## Lineage

```mermaid
flowchart TD
    n0["sase-1cc: Published agents-sidecar run state freezes mid-run: 8,659 of 15,457 records still say active/waiting days after the runs ended [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.cld][1] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:research.5h.cld][2] | check whether frozen published run state is caused by publishing inside the commit finalizer before done.json | 1 |
| read-by | [agent:research.5h.final][3] | Check overlap of existing beads with commit-stage latency recommendations | 1 |
| read-by | [agent:research.m.cld][4] | Verify status and links landed after timed-out update | 1 |
| read-by | [agent:research.m.final][5] | Check if stale published run-state bug matches my hood-snapshot measurement and whether it covers cross-owner republication | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5h.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5h.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.m.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.m.final/README.md

<!-- sase:referenced-by:end -->
