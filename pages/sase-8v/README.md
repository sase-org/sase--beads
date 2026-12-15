# Bead: sase-8v — Global agent hoods, reconstructable sidecars, and cached remote sync

[Bead Pages](../README.md) / sase-8v

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8v.land`
**Created:** 2026-07-23 12:58:56 EDT · **Closed:** 2026-07-24 18:36:20 EDT
**Plan:** [202607/global\_agent\_hoods.md](https://github.com/sase-org/sase--plans/blob/main/202607/global_agent_hoods.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/global_agent_hoods.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/global_agent_hoods.md

<!-- sase:links:end -->

## Description

Keep locally owned agent names identity-relative on disk while publishing globally unique username.machine.agent identities; make one agent commit publish its complete, revivable top-level hood with deterministic agent/family overviews; replace SASE_MACHINE with a linked SASE_AGENT; and make remote detection, cached integration, and explicit full synchronization truthful, fast, and recoverable.

## Notes

[2026-07-24T23:14:47Z · bryanbugyi34@gmail.com] COMMIT: d05f3bdf

[2026-07-30T22:13:20Z · bryanbugyi34@gmail.com] [2026-07-24T23:14:25Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: c21b399e7

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-8v.1](sase-8v.1.md) | Rust owner identity and relationship domain | ✓ closed | large | 2026-07-23 | 1 | 2 |
| [sase-8v.10](sase-8v.10.md) | Cross-machine verification, rollout, and documentation | ✓ closed | medium | 2026-07-23 | 1 | 1 |
| [sase-8v.2](sase-8v.2.md) | Nested identity config and initializer migration | ✓ closed | medium | 2026-07-23 | 1 | 1 |
| [sase-8v.3](sase-8v.3.md) | Identity-relative local persistence and registry compatibility | ✓ closed | large | 2026-07-23 | 1 | 1 |
| [sase-8v.4](sase-8v.4.md) | Owner-sharded v2 hood snapshots and beautiful overviews | ✓ closed | large | 2026-07-23 | 1 | 1 |
| [sase-8v.5](sase-8v.5.md) | Transactional import, v1 migration, and family revival | ✓ closed | large | 2026-07-23 | 1 | 2 |
| [sase-8v.6](sase-8v.6.md) | Linked SASE\_AGENT and automatic commit publication | ✓ closed | medium | 2026-07-23 | 1 | 1 |
| [sase-8v.7](sase-8v.7.md) | Foreign-only detection cache and no-network integration | ✓ closed | large | 2026-07-23 | 1 | 1 |
| [sase-8v.8](sase-8v.8.md) | Incoming-only badge, cached comprehensive update, and Updates-tab sync | ✓ closed | medium | 2026-07-23 | 1 | 1 |
| [sase-8v.9](sase-8v.9.md) | Athena chezmoi identity migration | ✓ closed | small | 2026-07-23 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-8v: Global agent hoods, reconstructable sidecars, and cached remote sync [closed]"]
    n1["sase-8v.1: Rust owner identity and relationship domain [closed]"]
    n2["sase-8v.10: Cross-machine verification, rollout, and documentation [closed]"]
    n3["sase-8v.2: Nested identity config and initializer migration [closed]"]
    n4["sase-8v.3: Identity-relative local persistence and registry compatibility [closed]"]
    n5["sase-8v.4: Owner-sharded v2 hood snapshots and beautiful overviews [closed]"]
    n6["sase-8v.5: Transactional import, v1 migration, and family revival [closed]"]
    n7["sase-8v.6: Linked SASE_AGENT and automatic commit publication [closed]"]
    n8["sase-8v.7: Foreign-only detection cache and no-network integration [closed]"]
    n9["sase-8v.8: Incoming-only badge, cached comprehensive update, and Updates-tab sync [closed]"]
    n10["sase-8v.9: Athena chezmoi identity migration [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
    n3 -.-> n4
    n3 -.-> n10
    n4 -.-> n2
    n4 -.-> n5
    n5 -.-> n6
    n5 -.-> n7
    n6 -.-> n2
    n6 -.-> n8
    n7 -.-> n2
    n7 -.-> n9
    n8 -.-> n9
    n9 -.-> n2
    n10 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8v.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8v.1.md) | [sase-8v.1](sase-8v.1.md) | 2 |
| [bbugyi200.athena.sase-8v.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8v.10/README.md) | [sase-8v.10](sase-8v.10.md) | 1 |
| [bbugyi200.athena.sase-8v.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8v.2.md) | [sase-8v.2](sase-8v.2.md) | 1 |
| [bbugyi200.athena.sase-8v.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8v.3.md) | [sase-8v.3](sase-8v.3.md) | 1 |
| [bbugyi200.athena.sase-8v.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8v.4.md) | [sase-8v.4](sase-8v.4.md) | 1 |
| [bbugyi200.athena.sase-8v.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8v.5.md) | [sase-8v.5](sase-8v.5.md) | 2 |
| [bbugyi200.athena.sase-8v.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8v.6/README.md) | [sase-8v.6](sase-8v.6.md) | 1 |
| [bbugyi200.athena.sase-8v.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8v.7.md) | [sase-8v.7](sase-8v.7.md) | 1 |
| [bbugyi200.athena.sase-8v.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8v.8/README.md) | [sase-8v.8](sase-8v.8.md) | 1 |
| [bbugyi200.athena.sase-8v.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8v.land/README.md) | [sase-8v](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d54a56f`](https://github.com/sase-org/sase-core/commit/d54a56fe185ed0b0a882e857781e4e4c836742b5) | feat(identity): add owner-aware relationship domain (sase-8v.1) | [sase-8v.1](sase-8v.1.md) | 2026-07-23 14:06:54 EDT |
| sase | [`de816e0`](https://github.com/sase-org/sase/commit/de816e064b19a40f4490f4aa1407e0e8093de614) | feat(identity): expose owner-aware agent facade (sase-8v.1) | [sase-8v.1](sase-8v.1.md) | 2026-07-23 14:07:30 EDT |
| sase | [`97230f1`](https://github.com/sase-org/sase/commit/97230f1a2901308ea2c28d1079d561ab00670847) | feat(identity)!: require nested owner configuration (sase-8v.2) | [sase-8v.2](sase-8v.2.md) | 2026-07-23 14:56:53 EDT |
| sase | [`5bf430b`](https://github.com/sase-org/sase/commit/5bf430b67eb42f61e5472f689e0cba4a0d276669) | feat(agent): persist local names relative to owner (sase-8v.3) | [sase-8v.3](sase-8v.3.md) | 2026-07-23 15:56:11 EDT |
| sase | [`2464be5`](https://github.com/sase-org/sase/commit/2464be5462bd99580d0a91b2802abea3560e9064) | feat(agents): publish owner-sharded v2 hood snapshots (sase-8v.4) | [sase-8v.4](sase-8v.4.md) | 2026-07-23 17:54:50 EDT |
| sase | [`9aab8a7`](https://github.com/sase-org/sase/commit/9aab8a713d27977956c68eb80b4affa9ac41a00b) | feat!: publish linked agent hoods after commits (sase-8v.6) | [sase-8v.6](sase-8v.6.md) | 2026-07-24 14:56:52 EDT |
| sase-core | [`sase-core@17b36ba`](https://github.com/sase-org/sase-core/commit/17b36baecd8f5b9351c6915d23f432f75af1b0ba) | feat: support transaction-gated imported agent families (sase-8v.5) | [sase-8v.5](sase-8v.5.md) | 2026-07-24 15:51:34 EDT |
| sase | [`2409ed2`](https://github.com/sase-org/sase/commit/2409ed2e37e454f712f44651534516d04517ef4f) | feat: import agent packages transactionally (sase-8v.5) | [sase-8v.5](sase-8v.5.md) | 2026-07-24 15:54:41 EDT |
| sase | [`f76a9ed`](https://github.com/sase-org/sase/commit/f76a9ede7738308fc89ca7cfe6f476e0a6598727) | feat: cache foreign agent state for offline integration (sase-8v.7) | [sase-8v.7](sase-8v.7.md) | 2026-07-24 17:07:49 EDT |
| sase | [`906690b`](https://github.com/sase-org/sase/commit/906690b506d82c39c7b970a30293fe580fda94ca) | feat(ace): separate cached agent updates from full sync (sase-8v.8) | [sase-8v.8](sase-8v.8.md) | 2026-07-24 17:44:06 EDT |
| sase | [`e47f240`](https://github.com/sase-org/sase/commit/e47f240e14efb6cc9c3c8112c756df4bcb09c0ae) | fix(agents): support same-user multi-machine imports (sase-8v.10) | [sase-8v.10](sase-8v.10.md) | 2026-07-24 18:13:45 EDT |
| sase | [`9b46bc9`](https://github.com/sase-org/sase/commit/9b46bc94bd0ad625ad9b405319ba10720b2b8fe6) | test(tui): refresh lane cleanup snapshot (sase-8v) | [sase-8v](README.md) | 2026-07-24 19:14:30 EDT |
| sase--plans | [`sase--plans@d05f3bd`](https://github.com/sase-org/sase--plans/commit/d05f3bdfbf156036c0b5e6ea73e3a4152cfd09f8) | docs: mark global agent hoods epic done (sase-8v) | [sase-8v](README.md) | 2026-07-24 19:14:46 EDT |
