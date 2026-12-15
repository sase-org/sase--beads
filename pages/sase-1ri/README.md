# Bead: sase-1ri — Bead update, claim, remove, and ready-mark events record the bead creator as actor instead of the acting agent

[Bead Pages](../README.md) / sase-1ri

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1rg.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rg.land/README.md) · **Size:** medium
**Created:** 2026-11-06 15:36:40 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-159][1] | Adjacent actor-attribution defect: link_added/link_removed events record the store owner |
| related | [bead:sase-15a][2] | Adjacent actor-attribution defect: note and +1 events record the bare local agent name |
| related | [bead:sase-1rg.10][3] | Template: sase-1rg.10 threaded the acting opener through run_open; this task applies the same fix to the remaining mutations |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-159/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15a/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1rg/sase-1rg.10.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1rg.10 (epic sase-1rg, PROPOSED FOLLOW-UP note #1); triaged by the
sase-1rg land agent on 2026-11-06. The epic plan anticipated this and deliberately kept it
out of the open-actor phase.

sase-1rg.10 fixed `run_open` in sase-core so `IssueOpened` records the acting opener
(`open_issue_with_actor`, `Option<String>` actor, store-owner fallback like close) instead
of `issue.created_by`. The same creator-as-actor pattern remains in every other mutation
listed below, so bead history blames the bead's creator (for phase beads, the epic's
creating session) for writes made by a different agent or human.

Call sites in sase-core `crates/sase_core/src/bead/mutation/` that pass
`&issue.created_by` (or `&ancestor.created_by`) as the `stage_event` actor:

- `notes_update.rs` `run_update`: the `IssueUpdated` event, plus the ancestor
  `IssueOpened` events from reopening closed ancestors.
- `claims.rs`: `run_claim_launch`, `run_claim_wait`, `run_claim_release`, and
  `run_preclaim` (`EpicWorkPreclaimed`).
- `close_remove.rs`: the `IssueRemoved` event in `remove_issues` / `remove_issue`.
- `store.rs`: the `ReadyMarked` / `ReadyUnmarked` event.

Fix: follow the sase-1rg.10 template (sase-core commit 28159925, sase commit a6fe55c1be).
Add an optional actor to each mutation, falling back to the store owner. Thread it
through the PyO3 bindings and the Python facades/CLI handlers (`resolve_mutation_author`).
Add Rust tests modelled on `mutation/tests/open.rs` and `mutation/tests/close.rs`, plus
Python tests. Move `sase-core-revision.txt` past the sase-core commit per
`docs/rust_backend.md`. For claims, decide deliberately whether the actor is the runner
(host) or the launched agent. The launched agent is already recorded in the payload.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/bead/mutation/{notes_update.rs,claims.rs,close_remove.rs,store.rs} stage_event actor = issue.created_by`

In a test store, create a bead as owner A, then run `sase bead update <id> --title X` (or `sase bead rm`, or a claim/release through the runner) as agent B. `sase bead history <id> --format full` records actor A, not B, on the IssueUpdated / IssueRemoved / claim events. In code: `grep -n 'created_by' crates/sase_core/src/bead/mutation/{notes_update,claims,close_remove,store}.rs` in sase-core shows each `stage_event` actor argument.


Bead event history and anything built on it (audits, `sase bead history`, health watches attributing demotions or claims to sessions) blame the bead creator, usually the epic-creating session for phase beads, instead of the real actor. No data loss, but it misleads investigations such as the sase-1rg F6 demotion analysis.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ri: Bead update, claim, remove, and ready-mark events record the bead creator as actor instead of the acting agent [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.mus][1] | research next-7 ranking: candidate detail | 1 |
| read-by | [agent:research.6j.cld][2] | Evaluating bug task beads for ranked fix list | 1 |
| read-by | [agent:sase-1rg.land][3] | Check status and links after timed-out link/update batch | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rg.land/README.md

<!-- sase:referenced-by:end -->
