# Bead: sase-ah — Make post-commit agent publication survive sidecar commits and unpublishable hoods

[Bead Pages](../README.md) / sase-ah

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-ah.land--code`
**Created:** 2026-07-28 14:19:09 EDT · **Closed:** 2026-07-28 16:38:23 EDT
**Plan:** [202607/agent\_publication\_reliability.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_publication_reliability.md)

## Previously Closed

> ↺ Closed 2026-07-28T20:03:59Z · done
>
> (none)
>
> Reopened 2026-07-28T20:05:05Z by `sase bead open`

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/agent_publication_reliability.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/agent_publication_reliability.md

<!-- sase:links:end -->

## Description

A `sase commit` inside an SDD sidecar checkout publishes to the sidecar's host project instead of failing after the commit already landed, and a publication request that can never be satisfied is retired with a recorded reason instead of cycling through quarantine forever.

## Notes

[2026-07-28T20:37:49Z · sase-ah.land] Landing audit confirmed all three phases closed and the publication outbox empty. Deployed and validated the five generated sase_chats provider copies with queued/quarantined/retired/mixed remediation, repaired the agent_publication_reliability and bead_pages prompt links, passed the 115 focused regressions, fixed the full-suite AF_UNIX scratch-path gate exposed during revalidation, and completed just check successfully with 0 queued, quarantined, retired, or stalled publication requests.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-ah.1](sase-ah.1.md) | Resolve the publication project from the committed repository path | ✓ closed | medium | 2026-07-28 | 1 | 1 |
| [sase-ah.2](sase-ah.2.md) | Retire publication requests that can never be published | ✓ closed | medium | 2026-07-28 | 1 | 1 |
| [sase-ah.3](sase-ah.3.md) | Operator surface for retired requests and residue cleanup | ✓ closed | small | 2026-07-28 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-ah: Make post-commit agent publication survive sidecar commits and unpublishable hoods [closed]"]
    n1["sase-ah.1: Resolve the publication project from the committed repository path [closed]"]
    n2["sase-ah.2: Retire publication requests that can never be published [closed]"]
    n3["sase-ah.3: Operator surface for retired requests and residue cleanup [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ah.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ah.1/README.md) | [sase-ah.1](sase-ah.1.md) | 1 |
| [bbugyi200.athena.sase-ah.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ah.2/README.md) | [sase-ah.2](sase-ah.2.md) | 1 |
| [bbugyi200.athena.sase-ah.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ah.3/README.md) | [sase-ah.3](sase-ah.3.md) | 1 |
| [bbugyi200.athena.sase-ah.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-ah.land.md) | [sase-ah](README.md) | 5 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4fc555d`](https://github.com/sase-org/sase/commit/4fc555db0a6b86ccd1f5437c49fdfa668495e169) | fix(commit): resolve publication targets by repository path (sase-ah.1) | [sase-ah.1](sase-ah.1.md) | 2026-07-28 14:38:03 EDT |
| sase | [`d8afeb7`](https://github.com/sase-org/sase/commit/d8afeb7b0c0331c24d9bdcf7a4c78679020c9548) | fix(agents-sync): retire terminal publication requests (sase-ah.2) | [sase-ah.2](sase-ah.2.md) | 2026-07-28 14:47:14 EDT |
| sase | [`ee5938a`](https://github.com/sase-org/sase/commit/ee5938a20b9a42b247a73601c2accc3d5d984504) | feat(agents-sync): surface retired publication requests to operators (sase-ah.3) | [sase-ah.3](sase-ah.3.md) | 2026-07-28 15:22:12 EDT |
| sase--plans | [`sase--plans@70c1bad`](https://github.com/sase-org/sase--plans/commit/70c1bad837ffe3793f1ac982d6d0a678b022a0a3) | docs(plans): restore prompt provenance links | [sase-ah](README.md) | 2026-07-28 16:04:22 EDT |
| sase | [`8d34bc9`](https://github.com/sase-org/sase/commit/8d34bc9ae0f093f4170229cf78a7dafe8007a26f) | test: keep suite gate socket paths below Linux limits | [sase-ah](README.md) | 2026-07-28 16:38:40 EDT |
| sase--plans | [`sase--plans@c6ed839`](https://github.com/sase-org/sase--plans/commit/c6ed839e38e6e5fb17de05434d55b6c9d17da2f7) | docs(plans): finish agent publication reliability epic | [sase-ah](README.md) | 2026-07-28 16:41:09 EDT |
| sase | [`7ba8b1c`](https://github.com/sase-org/sase/commit/7ba8b1ceab7d6652e011ac4461c1745e69f91997) | test: preserve suite-gate holder status at timeout | [sase-ah](README.md) | 2026-07-28 17:01:02 EDT |
| sase--plans | [`sase--plans@8b355b2`](https://github.com/sase-org/sase--plans/commit/8b355b2d855897701b4dfa7fa1919306126ba777) | docs(plans): restore tribe wait prompt provenance | [sase-ah](README.md) | 2026-07-28 17:08:58 EDT |
