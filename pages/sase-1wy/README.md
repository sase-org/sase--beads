# Bead: sase-1wy — Revive audit log never records capability\_check refusals ('not revivable: missing …')

[Bead Pages](../README.md) / sase-1wy

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1wv.land` · **Size:** small
**Created:** 2026-12-08 20:37:22 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-19q][1] | Both affect sase revive-log usefulness: 19q crashes --since queries; this bead adds the missing refusal events those queries would count |
| related | [bead:sase-1wx][2] | Both from sase-1wv.8's revive audit: docs drift on bundle preservation vs missing refusal events in the same revive path |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-19q/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wx/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/ace/tui/actions/agents/_revive_execution.py (_durably_revivable refusal in single and batch revive)`

In `src/sase/ace/tui/actions/agents/_revive_execution.py`, a row that fails the `durably_revivable` capability check never reaches the revive audit log:

- single path (~line 89): `if not _durably_revivable(agent)` notifies "This archive record is not revivable: missing …" and returns an `AgentReviveDelta` with a `capability_check` failure **before** `log_revive_started`, and nothing calls `log_revive_failure` for it;
- batch path `_do_revive_agents` (~line 345): blocked agents become `blocked_failed_records` and are filtered out of `valid_agents` before `log_revive_started`; the records are added to the returned `failed_records` but are never passed to `log_revive_failure`.

So `agent_revive_failed` (`src/sase/ace/tui/actions/agents/_revive_log.py`) is never emitted for refusals. Evidence: apollo's revive log shows 0 revive events from 2026-09-01 to 2026-12-08 although Bryan reports restore failing often (sase-1wv.8 re-measured it).

Fix: emit `log_revive_failure(..., stage="capability_check")` for every refused row on both paths (decide whether a started event should precede it), and add tests that a refused single and batch revive each write one `agent_revive_failed` event that `sase revive-log` reports.

Proposed by sase-1wv.8 (PROPOSED FOLLOW-UP #2, 2026-12-08); triaged by sase-1wv.land on master 4cb2ec9d0c.


`sase revive-log` cannot measure restore failures, so the most common restore failure the user sees is invisible to diagnostics, and any claim about restore reliability (the SASE blog's agent_archive disclaimer included) has to rest on anecdote.

## Lineage

```mermaid
flowchart TD
    n0["sase-1wy: Revive audit log never records capability_check refusals ('not revivable: missing …') [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Evaluating bug task beads for ranked fix list | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md

<!-- sase:referenced-by:end -->
