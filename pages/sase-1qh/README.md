# Bead: sase-1qh — Stop recurring agent\_publication error notifications

[Bead Pages](../README.md) / sase-1qh

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.5l.linker.w0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.5l.linker.w0.md) · **Assignee:** `sase-1qh.land`
**Created:** 2026-10-31 12:01:49 EDT
**Plan:** [202610/agent\_publication\_notifications.md](https://github.com/sase-org/sase--plans/blob/main/202610/agent_publication_notifications.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/agent_publication_notifications.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/agent_publication_notifications.md

<!-- sase:links:end -->

## Description

Approving a plan and running research agents no longer produce `agent_publication` error notifications. Any refusal that remains states its real reason and retires instead of repeating. Rows already stuck by these bugs clear through verified acknowledgment, not by being dropped.

## Notes

[2026-11-02T21:33:31Z · sase-1pt.9.land] DISCOVERED ISSUE (sase-1pt.9 installed re-prove audit, 2026-11-02): 2 of 73 sampled no-conflict runs have hood rows still quarantined with 'agent-hood publication did not complete within 120s' (runs 20261031100840 research.5l.image and 20261031100841 research.5l.linker, scope linked/research sidecar; both committed fine: dfc7414f / 938833f9). Live agents-publication-outbox holds 3548 rows (3545 quarantined non-terminal, 1 active, 2 terminal); only these 2 match sampled run_ids. Drains in the Oct30-Nov01 window: 109 published, 30 no_requests, 18 lock_busy, 6 failed, 19 timeout (17 are the same 120s hood alarm, plus git-permission and page-materialization errors). This corroborates sase-1qh.7 stuck-row-cleanup scope; proposed by bead sase-1pt.9, no new task filed for these two rows.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1qh.1](sase-1qh.1.md) | Planner prompt-archive rows use linked (page-only) scope | ✓ closed | medium | 2026-10-31 | 1 | 1 |
| [sase-1qh.2](sase-1qh.2.md) | Report the real refusal reason and retire repeated refusals | ✓ closed | medium | 2026-10-31 | 1 | 1 |
| [sase-1qh.3](sase-1qh.3.md) | Stop re-scanning already-published bytes on every hood publish | ✓ closed | medium | 2026-10-31 | 1 | 1 |
| [sase-1qh.4](sase-1qh.4.md) | Deferred restore rebuilds the plan-named planner archive (sase-1c0) | ✓ closed | medium | 2026-10-31 | 1 | 1 |
| [sase-1qh.5](sase-1qh.5.md) | Parse bracketed footer values that lack a link definition | ✓ closed | small | 2026-10-31 | 1 | 2 |
| [sase-1qh.6](sase-1qh.6.md) | Report-first re-scope repair for proven planner rows | ✓ closed | medium | 2026-10-31 | 1 | 1 |
| [sase-1qh.7](sase-1qh.7.md) | Clear the already-stuck planner and research rows | ◐ in_progress | small | 2026-10-31 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1qh: Stop recurring agent_publication error notifications [in_progress]"]
    n1["sase-1qh.1: Planner prompt-archive rows use linked (page-only) scope [closed]"]
    n2["sase-1qh.2: Report the real refusal reason and retire repeated refusals [closed]"]
    n3["sase-1qh.3: Stop re-scanning already-published bytes on every hood publish [closed]"]
    n4["sase-1qh.4: Deferred restore rebuilds the plan-named planner archive (sase-1c0) [closed]"]
    n5["sase-1qh.5: Parse bracketed footer values that lack a link definition [closed]"]
    n6["sase-1qh.6: Report-first re-scope repair for proven planner rows [closed]"]
    n7["sase-1qh.7: Clear the already-stuck planner and research rows [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n1 -.-> n4
    n2 -.-> n6
    n3 -.-> n7
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1qh.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qh.1/README.md) | [sase-1qh.1](sase-1qh.1.md) | 1 |
| [bbugyi200.athena.sase-1qh.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qh.2.md) | [sase-1qh.2](sase-1qh.2.md) | 1 |
| [bbugyi200.athena.sase-1qh.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qh.3.md) | [sase-1qh.3](sase-1qh.3.md) | 1 |
| [bbugyi200.athena.sase-1qh.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qh.4/README.md) | [sase-1qh.4](sase-1qh.4.md) | 1 |
| [bbugyi200.athena.sase-1qh.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qh.5/README.md) | [sase-1qh.5](sase-1qh.5.md) | 2 |
| [bbugyi200.athena.sase-1qh.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qh.6/README.md) | [sase-1qh.6](sase-1qh.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`30e012b`](https://github.com/sase-org/sase/commit/30e012baaad77f98f9c68f494a73cf48565970c4) | perf(agents-sync): reuse published protection scans | [sase-1qh.3](sase-1qh.3.md) | 2026-10-31 13:15:14 EDT |
| sase | [`9409312`](https://github.com/sase-org/sase/commit/9409312d1e2871c4433947213c9833d609b3540f) | feat(agents-sync): enqueue planner prompt archives with linked scope | [sase-1qh.1](sase-1qh.1.md) | 2026-10-31 13:18:21 EDT |
| sase-core | [`sase-core@764317b`](https://github.com/sase-org/sase-core/commit/764317b90c80784f2dc0f463a1631921d3f4379f) | fix(commit-footer): project bare label for undefined bracket links | [sase-1qh.5](sase-1qh.5.md) | 2026-10-31 13:36:21 EDT |
| sase | [`cb7ab28`](https://github.com/sase-org/sase/commit/cb7ab28e4ba9cdebe52acf4fad0dd58a31501f89) | fix(artifact-links): unwrap bracketed bead trailers with versioned stitch cache | [sase-1qh.5](sase-1qh.5.md) | 2026-10-31 13:37:37 EDT |
| sase | [`ae2c65d`](https://github.com/sase-org/sase/commit/ae2c65dd293f5f73513c1baccb08e313b1c53346) | feat(agents-sync): report real refusal reason and retire repeated refusals | [sase-1qh.2](sase-1qh.2.md) | 2026-10-31 14:20:21 EDT |
| sase | [`f1dcab6`](https://github.com/sase-org/sase/commit/f1dcab6dae643212b225462161dd313787d7e632) | feat(agents-sync): restore planner prompt archives under their plan name | [sase-1qh.4](sase-1qh.4.md) | 2026-10-31 14:32:35 EDT |
| sase | [`4900d9a`](https://github.com/sase-org/sase/commit/4900d9a0f3c13ec3aac25521b8a6002261e71651) | feat(agents-sync): repair proven planner scopes | [sase-1qh.6](sase-1qh.6.md) | 2026-10-31 15:17:42 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:18b--code][1] | Check whether the active publication errors epic owns the two publication-protection failures | 1 |
| read-by | [agent:research.39.cld][2] | research: catalog the agent_publication errors that followed async publication | 1 |
| read-by | [agent:research.39.grk][3] | Cite epic and phase evidence for async publication and live errors | 2 |
| read-by | [agent:research.3a.grk][4] | Need live epic scopes and high-impact candidate task details to rank work without colliding with in-flight epics | 1 |
| read-by | [agent:research.4a.grk][5] | Need hijack/publication/TUI epic status and remaining small-CI candidate details | 1 |
| read-by | [agent:research.4a.mus][6] | research next-7 ranking: publication error epic scope | 1 |
| read-by | [agent:sase-1qh.1][7] | Need the parent epic scope, decisions, and phase list | 1 |
| read-by | [agent:sase-1qh.4][8] | epic context | 2 |
| read-by | [agent:sase-1qh.5][9] | epic context decisions | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.18b.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.39.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.39.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qh.1/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qh.4/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qh.5/README.md

<!-- sase:referenced-by:end -->
