# Bead: sase-8y — Claimed bead status for pre-launch agent reservations

[Bead Pages](../README.md) / sase-8y

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8y.land`
**Created:** 2026-07-24 16:21:12 EDT · **Closed:** 2026-07-24 18:38:03 EDT
**Plan:** [sase/repos/plans/202607/claimed\_bead\_status.md](https://github.com/sase-org/sase--plans/blob/main/sase/repos/plans/202607/claimed_bead_status.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/claimed_bead_status.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/claimed_bead_status.md

<!-- sase:links:end -->

## Description

A bead whose agent has started but has not yet reached model execution shows a durable `claimed` status across every bead surface, the claim is released back to `open` when that agent dies before launching, and `sase bead work` keeps deciding purely from live agent liveness.

## Notes

[2026-07-24T23:12:08Z · bryanbugyi34@gmail.com] COMMIT: 6b7f40b8

[2026-07-30T22:14:28Z · bryanbugyi34@gmail.com] [2026-07-24T22:58:02Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: abaa41f5b

[2026-07-30T22:14:31Z · bryanbugyi34@gmail.com] [2026-07-24T23:04:47Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: ad58ca2

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-8y.1](sase-8y.1.md) | Rust core claimed status value | ✓ closed | medium | 2026-07-24 | 1 | 1 |
| [sase-8y.2](sase-8y.2.md) | Rust core claim and release mutations | ✓ closed | medium | 2026-07-24 | 1 | 1 |
| [sase-8y.3](sase-8y.3.md) | Python status model and presentation | ✓ closed | medium | 2026-07-24 | 1 | 1 |
| [sase-8y.4](sase-8y.4.md) | Runner claim lifecycle | ✓ closed | medium | 2026-07-24 | 1 | 1 |
| [sase-8y.5](sase-8y.5.md) | Stale claim reconciler and doctor check | ✓ closed | medium | 2026-07-24 | 1 | 1 |
| [sase-8y.6](sase-8y.6.md) | ACE and clan summary visuals | ✓ closed | small | 2026-07-24 | 1 | 1 |
| [sase-8y.7](sase-8y.7.md) | Documentation and agent-facing guidance | ✓ closed | small | 2026-07-24 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-8y: Claimed bead status for pre-launch agent reservations [closed]"]
    n1["sase-8y.1: Rust core claimed status value [closed]"]
    n2["sase-8y.2: Rust core claim and release mutations [closed]"]
    n3["sase-8y.3: Python status model and presentation [closed]"]
    n4["sase-8y.4: Runner claim lifecycle [closed]"]
    n5["sase-8y.5: Stale claim reconciler and doctor check [closed]"]
    n6["sase-8y.6: ACE and clan summary visuals [closed]"]
    n7["sase-8y.7: Documentation and agent-facing guidance [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
    n3 -.-> n6
    n4 -.-> n5
    n4 -.-> n7
    n5 -.-> n7
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8y.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8y.1/README.md) | [sase-8y.1](sase-8y.1.md) | 1 |
| [bbugyi200.athena.sase-8y.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8y.2/README.md) | [sase-8y.2](sase-8y.2.md) | 1 |
| [bbugyi200.athena.sase-8y.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8y.3/README.md) | [sase-8y.3](sase-8y.3.md) | 1 |
| [bbugyi200.athena.sase-8y.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8y.4/README.md) | [sase-8y.4](sase-8y.4.md) | 1 |
| [bbugyi200.athena.sase-8y.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8y.5/README.md) | [sase-8y.5](sase-8y.5.md) | 1 |
| [bbugyi200.athena.sase-8y.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8y.6/README.md) | [sase-8y.6](sase-8y.6.md) | 1 |
| [bbugyi200.athena.sase-8y.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8y.7/README.md) | [sase-8y.7](sase-8y.7.md) | 1 |
| [bbugyi200.athena.sase-8y.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8y.land.md) | [sase-8y](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@6dc2a99`](https://github.com/sase-org/sase-core/commit/6dc2a990b8330dec9985155228157ac38a144894) | feat(bead): add claimed status wire support (sase-8y.1) | [sase-8y.1](sase-8y.1.md) | 2026-07-24 16:28:56 EDT |
| sase-core | [`sase-core@793234e`](https://github.com/sase-org/sase-core/commit/793234e76fe6784cd13c78ad9ebd6a2a98729b6a) | feat(bead): add agent wait claim mutations (sase-8y.2) | [sase-8y.2](sase-8y.2.md) | 2026-07-24 16:38:33 EDT |
| sase | [`5ca1756`](https://github.com/sase-org/sase/commit/5ca1756fc685499fa42e8a784ae5c3beb7e5c39e) | feat(beads): add claimed status read-side support (sase-8y.3) | [sase-8y.3](sase-8y.3.md) | 2026-07-24 16:48:00 EDT |
| sase | [`408b789`](https://github.com/sase-org/sase/commit/408b7894952c7c8504915df22e6f1ac68cae1048) | feat(beads): manage claims across runner lifecycle (sase-8y.4) | [sase-8y.4](sase-8y.4.md) | 2026-07-24 17:13:20 EDT |
| sase | [`cf1d3aa`](https://github.com/sase-org/sase/commit/cf1d3aa4fc181597d71ddbcb19e9908e1e2928b9) | feat: render claimed bead status in TUI (sase-8y.6) | [sase-8y.6](sase-8y.6.md) | 2026-07-24 17:17:52 EDT |
| sase | [`bd7ad46`](https://github.com/sase-org/sase/commit/bd7ad46a43a2c894aec15d319ec069a1ae25c451) | feat(beads): reconcile stale pre-launch claims (sase-8y.5) | [sase-8y.5](sase-8y.5.md) | 2026-07-24 17:40:57 EDT |
| sase | [`3b5937b`](https://github.com/sase-org/sase/commit/3b5937b986bf37520a852eb5954c8fc642d1ea9f) | docs(beads): document the claimed bead status (sase-8y.7) | [sase-8y.7](sase-8y.7.md) | 2026-07-24 18:04:11 EDT |
| sase | [`d0495f1`](https://github.com/sase-org/sase/commit/d0495f1cba07b4706cc7696a1561d9fa0a0c3343) | fix: finish claimed status landing cleanup (sase-8y) | [sase-8y](README.md) | 2026-07-24 18:58:11 EDT |
| sase-core | [`sase-core@ad58ca2`](https://github.com/sase-org/sase-core/commit/ad58ca21a929c3dae4f173ba1bb9ef140872a0f4) | fix(bead): accept claimed status in compatibility schemas (sase-8y) | [sase-8y](README.md) | 2026-07-24 19:04:47 EDT |
| sase--plans | [`sase--plans@b0cd39b`](https://github.com/sase-org/sase--plans/commit/b0cd39bb3483641acc17022bc4dcde110ce4d169) | docs: mark claimed status epic complete (sase-8y) | [sase-8y](README.md) | 2026-07-24 19:12:12 EDT |
