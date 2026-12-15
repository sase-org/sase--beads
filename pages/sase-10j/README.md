# Bead: sase-10j — Failed monitor member permanently blocks family wait resolution

[Bead Pages](../README.md) / sase-10j

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.kellys_mbp.0i.f0` · **Assignee:** `sase-10j.land`
**Created:** 2026-09-13 21:53:03 EDT · **Closed:** 2026-09-14 16:31:50 EDT
**Plan:** [202609/failed\_monitor\_blocks\_family\_wait.md](https://github.com/sase-org/sase--plans/blob/main/202609/failed_monitor_blocks_family_wait.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/failed_monitor_blocks_family_wait.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/failed_monitor_blocks_family_wait.md

<!-- sase:links:end -->

## Description

A family wait resolves once a lane recovers from a failed shell member via a same-kind retry, monitor starts stop minting doomed family members or stealing live workspace claims, and permanently blocked waiters surface as notifications.

## Notes

[2026-09-14T20:31:50Z · sase-10j.land] Verified the linked epic plan, the epic record, all three closed phase records, every child note, the three bead-attributed commits (3d74d690a2, cb1076e855, b6048061be), and the resulting current source. Same-kind shell supersession remains generation-local and fail-closed for the newest or different-kind failures; monitor starts preflight workspace ownership before member creation, adopt only matching dead-holder lane claims, retain the acknowledgement-race backstop, and PID-guard no-op rollback releases; terminal wait blockers upsert one waiter-keyed notification with blocker identity and recovery guidance. Reviewed all non-epic commits since 3d74d690a2: concurrent monitor start/store refactors, zero-weight propagation, later lookup changes, wait-check documentation, and conflict-test drift are integrated with the final implementations; no duplicate or conflicting source path remains. The two PROPOSED FOLLOW-UP entries from sase-10j.1 were rechecked and declined as already resolved by later commits: both named monitor tests pass ruff format checking, and resolve_ref_from_link_index is public with just symvision clean, so no task bead was warranted. Verification passed: 120 focused wait/chop/monitor tests and just check, whose scoped tests escalated to the full non-slow, non-visual suite. sase bead epic-symbols reported no entries. During the long verification run origin/master advanced through 3efd7d6c60, 6b4bee96dd, and 00acd607fa; fast-forwarded and reviewed the queued-family presentation, global-state harness filtering, and pager-conversation changes. None touches the epic implementation paths or duplicates wait resolution, monitor-claim, or terminal-notification behavior. Re-ran the 120 focused tests and just symvision successfully on integrated HEAD 00acd607fa.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-10j.1](sase-10j.1.md) | Superseded failed shell members stop blocking family waits | ✓ closed | medium | 2026-09-13 | 1 | 1 |
| [sase-10j.2](sase-10j.2.md) | Monitor start stops minting doomed members and stealing live claims | ✓ closed | medium | 2026-09-13 | 1 | 1 |
| [sase-10j.3](sase-10j.3.md) | Surface permanently blocked waiters instead of only logging | ✓ closed | small | 2026-09-13 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-10j: Failed monitor member permanently blocks family wait resolution [closed]"]
    n1["sase-10j.1: Superseded failed shell members stop blocking family waits [closed]"]
    n2["sase-10j.2: Monitor start stops minting doomed members and stealing live claims [closed]"]
    n3["sase-10j.3: Surface permanently blocked waiters instead of only logging [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-10j.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-10j.2/README.md) | [sase-10j.2](sase-10j.2.md) | 1 |
| [bbugyi200.apollo.sase-10j.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-10j.3/README.md) | [sase-10j.3](sase-10j.3.md) | 1 |
| [bbugyi200.kellys\_mbp.sase-10j.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.kellys_mbp.sase-10j.1/README.md) | [sase-10j.1](sase-10j.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3d74d69`](https://github.com/sase-org/sase/commit/3d74d690a2f55474ea8c297da9db67d9dca4f744) | fix(wait-dependency): stop superseded failed shell members from blocking family waits | [sase-10j.1](sase-10j.1.md) | 2026-09-13 23:56:29 EDT |
| sase | [`cb1076e`](https://github.com/sase-org/sase/commit/cb1076e85515292d2fc420825d4909d1b0b878ac) | fix(wait): notify terminally blocked waiters | [sase-10j.3](sase-10j.3.md) | 2026-09-14 08:36:46 EDT |
| sase | [`b604806`](https://github.com/sase-org/sase/commit/b6048061be5d2ce02dc582a7e63a31527fe93f30) | fix(monitor): preflight monitor workspace claims | [sase-10j.2](sase-10j.2.md) | 2026-09-14 15:50:56 EDT |
