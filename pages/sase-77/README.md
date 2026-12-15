# Bead: sase-77 — Codebase-wide git index.lock retry and stale-lock recovery

[Bead Pages](../README.md) / sase-77

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-19 09:20:29 EDT · **Closed:** 2026-07-19 12:04:27 EDT
**Plan:** [202607/git\_index\_lock\_retry.md](https://github.com/sase-org/sase--plans/blob/main/202607/git_index_lock_retry.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/git_index_lock_retry.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/git_index_lock_retry.md

<!-- sase:links:end -->

## Description

Every git invocation in sase survives transient .git/index.lock contention via bounded backoff retries and, when retries are exhausted, safe automatic removal of provably-stale lock files followed by one final retry — replacing today's three inconsistent ad-hoc mechanisms with one shared policy.

## Notes

[2026-07-19T17:17:25Z · bryanbugyi34@gmail.com] COMMIT: 76bdc6e

[2026-07-30T22:07:22Z · bryanbugyi34@gmail.com] [2026-07-19T17:12:57Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 600f8386f

[2026-07-30T22:07:25Z · bryanbugyi34@gmail.com] [2026-07-19T17:15:22Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 50f0718b7

[2026-07-30T22:07:28Z · bryanbugyi34@gmail.com] [2026-07-19T17:16:41Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: bd7f96971

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-77.1](sase-77.1.md) | Shared git lock retry policy | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-77.2](sase-77.2.md) | Route high-traffic git runners | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-77.3](sase-77.3.md) | Migrate remaining git call sites | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-77.4](sase-77.4.md) | Lock recovery exercises | ✓ closed | small | 2026-07-19 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-77: Codebase-wide git index.lock retry and stale-lock recovery [closed]"]
    n1["sase-77.1: Shared git lock retry policy [closed]"]
    n2["sase-77.2: Route high-traffic git runners [closed]"]
    n3["sase-77.3: Migrate remaining git call sites [closed]"]
    n4["sase-77.4: Lock recovery exercises [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-77.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-77.1/README.md) | [sase-77.1](sase-77.1.md) | 1 |
| [bbugyi200.athena.sase-77.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-77.2/README.md) | [sase-77.2](sase-77.2.md) | 1 |
| [bbugyi200.athena.sase-77.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-77.3/README.md) | [sase-77.3](sase-77.3.md) | 1 |
| [bbugyi200.athena.sase-77.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-77.4/README.md) | [sase-77.4](sase-77.4.md) | 1 |
| [bbugyi200.athena.sase-77.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-77.land.md) | [sase-77](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7257829`](https://github.com/sase-org/sase/commit/7257829889ad52f7138f7b3d71da344961e12478) | feat(git): add shared index lock retry policy (sase-77.1) | [sase-77.1](sase-77.1.md) | 2026-07-19 09:48:22 EDT |
| sase | [`4060ac6`](https://github.com/sase-org/sase/commit/4060ac6456d2ed8cca1b23371bc569e255ffb752) | fix(git): recover high-traffic runners from index locks (sase-77.2) | [sase-77.2](sase-77.2.md) | 2026-07-19 10:08:03 EDT |
| sase | [`09fa3fe`](https://github.com/sase-org/sase/commit/09fa3fe1e8b6a29532127ade5be2e020fd06388a) | fix(git): apply lock recovery to remaining mutation runners (sase-77.3) | [sase-77.3](sase-77.3.md) | 2026-07-19 10:36:26 EDT |
| sase | [`c7b84dc`](https://github.com/sase-org/sase/commit/c7b84dc46e6106a9a38aacab97b2fa4c7e8d8b71) | test(git): exercise lock recovery end-to-end across representative flows (sase-77.4) | [sase-77.4](sase-77.4.md) | 2026-07-19 10:44:43 EDT |
| sase | [`50f0718`](https://github.com/sase-org/sase/commit/50f0718b77722959fd7eb34d6337a853d8f74ae2) | fix(sdd): recover remaining Git index lock contention (sase-77) | [sase-77](README.md) | 2026-07-19 13:13:50 EDT |
| sase | [`bd7f969`](https://github.com/sase-org/sase/commit/bd7f969711101f08a5867fa6821933f29f4f5f2b) | fix(sdd): expose the shared lock retry schedule (sase-77) | [sase-77](README.md) | 2026-07-19 13:16:40 EDT |
| sase--plans | [`sase--plans@76bdc6e`](https://github.com/sase-org/sase--plans/commit/76bdc6e27d046ee1e7a05292abcaacf25e7b206f) | docs(plans): mark Git lock retry epic done (sase-77) | [sase-77](README.md) | 2026-07-19 13:17:25 EDT |
