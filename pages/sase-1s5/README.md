# Bead: sase-1s5 — Health-watch fixes: wait notices name their waiter, failed staged-monitor sessions never park waiters silently, fleet snapshots build within their refresh timeout, and dismissed runs converge in the published agents sidecar

[Bead Pages](../README.md) / sase-1s5

**Status:** ○ open · **Type:** ▸ plan · **Tier:** epic · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.cy--6` · **Assignee:** `sase-1s5.land`
**Created:** 2026-11-08 06:51:27 EST
**Plan:** [202611/health\_watch\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/health_watch_fixes.md)

## Previously Closed

> ↺ Closed 2026-11-09T12:21:18Z · done
>
> (none)
>
> Reopened 2026-11-09T15:50:31Z by `sase bead open`

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/health_watch_fixes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202611/health_watch_fixes.md

<!-- sase:links:end -->

## Description

Every "Wait dependency can never self-resolve" notice names the blocked agent (never a project key). An agent waiting on a session whose root turn and monitor both failed is flagged within one wait_checks pass instead of waiting silently. apollo's presentation fleet snapshot builds in well under the gateway's 4 s refresh timeout, so remote fleet readers stop receiving stale "timeout" snapshots every minute. agent_state_refresh finds each run's dismissed bundle by exact identity, so dismissed runs stop being published as active or waiting forever, and an incomplete dismissal lookup is never reported as live.

## Notes

[2026-11-09T12:21:18Z · 1a8--code] Landing tale closed this epic after sase-1s5.land was dismissed. Phase 1 closed (sase ed534b0a9f). Phase 2 closed (sase-core bee250a3, released v0.44.1); F10 AFTER on apollo (reinstalled 2026-11-09 ~10:27 UTC): 89 presentation builds 480–1243 ms mean 604, all INFO, timed_out_waiters=0, 0 504s, catalog 0.556s; noted on sase-1s5.2 and sase-1j1.6 (left open). Phase 3 landed exact-run dismissal lookup in sase-core and sase; F11 athena report-only pass (0 incomplete, dismissed conversions, live 0–5). Follow-up triage: sase-1s5.3's rust-extension test attached as DISCOVERED ISSUE on in-progress epic sase-th (corroborates note #9); no new task; closed sase-1rq.2.1.4.1.5.2 is a different contention-env failure of the same node. Integration: git log on changed paths since the epic started showed no conflicting commits (sase last 82cf081fc4 split observations; core last 65925ca8 hijack). epic-symbols none. just symvision clean. apollo_rollout=gate: apollo F11 measurement follows in the reinstall gate turn.

[2026-11-20T20:20:42Z · sase-1tz.4.1.2] The gateway_swr change in sase-1tz.4.1.2 changes how ordinary readers are served: once the presentation snapshot is stale, the gateway starts or joins one single-flight rebuild and immediately returns the cached copy marked stale with reason revalidating for up to five minutes of snapshot age. It does not shorten build duration or change forced-refresh/cold-cache bounded waits; older stale snapshots use the existing bounded wait before stale fallback.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1s5.1](sase-1s5.1.md) | Terminal-blocked wait notices name their waiter, and the silent-waiter case is reproduced and closed | ✓ closed | medium | 2026-11-08 | 1 | 1 |
| [sase-1s5.2](sase-1s5.2.md) | Batched dismissal-lineage resolution makes fleet snapshot builds fast | ✓ closed | medium | 2026-11-08 | 1 | 1 |
| [sase-1s5.3](sase-1s5.3.md) | State repair finds dismissed bundles by exact run identity and never reads an incomplete lookup as live | ○ open | medium | 2026-11-08 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1s5: Health-watch fixes: wait notices name their waiter, failed staged-monitor sessions never park waiters silently, fleet snapshots build within their refresh timeout, and dismissed runs converge in the published agents sidecar [open]"]
    n1["sase-1s5.1: Terminal-blocked wait notices name their waiter, and the silent-waiter case is reproduced and closed [closed]"]
    n2["sase-1s5.2: Batched dismissal-lineage resolution makes fleet snapshot builds fast [closed]"]
    n3["sase-1s5.3: State repair finds dismissed bundles by exact run identity and never reads an incomplete lookup as live [open]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1s5.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1s5.1/README.md) | [sase-1s5.1](sase-1s5.1.md) | 1 |
| [bbugyi200.athena.sase-1s5.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1s5.2/README.md) | [sase-1s5.2](sase-1s5.2.md) | 1 |
| [bbugyi200.athena.sase-1s5.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1s5.3.md) | [sase-1s5.3](sase-1s5.3.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ed534b0`](https://github.com/sase-org/sase/commit/ed534b0a9f681842997bb07e38a02e0dcf478e1f) | fix(wait-checks): name waiter from agent\_meta and close silent-waiter gap | [sase-1s5.1](sase-1s5.1.md) | 2026-11-08 07:25:44 EST |
| sase-core | [`sase-core@bee250a`](https://github.com/sase-org/sase-core/commit/bee250a33514a48e6bc422618c1a8c6ab661c039) | perf(agent-scan): batch dismissal-lineage walks by project/workflow pair | [sase-1s5.2](sase-1s5.2.md) | 2026-11-08 07:42:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1a8--code][1] | Need epic status before close notes | 2 |
| read-by | [agent:research.4a.grk][2] | Need live next-ten/release epic scopes and whether prior picks are already owned | 3 |
| read-by | [agent:research.4a.mus][3] | research next-7 ranking: health-watch scope | 1 |
| read-by | [agent:research.8p.cld][4] | fact check agent restore failure modes for blog | 1 |
| read-by | [agent:sase-1s5.1][5] | Need epic context | 1 |
| read-by | [agent:sase-1s5.2][6] | Need parent epic decisions, notes, and whether earlier phases already landed | 1 |
| read-by | [agent:sase-1tz.4.1.2][7] | Need the related gateway wait behavior scope before recording the cross-bead relationship | 2 |
| read-by | [agent:sase-1tz.4.1.land][8] | Land sase-1tz.4.1: confirm relationship and summary notes from its phases | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1a8.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.8p.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1s5.1/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1s5.2.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.2/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.land/README.md

<!-- sase:referenced-by:end -->
