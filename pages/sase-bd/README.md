# Bead: sase-bd — Idempotent bead close-and-publish, then repair the projection

[Bead Pages](../README.md) / sase-bd

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bd.land`
**Created:** 2026-07-30 13:43:32 EDT · **Closed:** 2026-07-30 18:55:45 EDT
**Plan:** [202607/bead\_close\_integrity.md](https://github.com/sase-org/sase--plans/blob/main/202607/bead_close_integrity.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/bead_close_integrity.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/bead_close_integrity.md

<!-- sase:links:end -->

## Description

Closing an already-closed bead is a verified no-op that writes no event, no commit and no changed byte; a second close that arrives anyway cannot move a close timestamp or erase a close reason; concurrent note appends converge instead of overwriting each other; and the 313 bead rows already damaged by past duplicate closes are repaired by re-deriving `issues.jsonl` from the canonical event log rather than by rewriting history.

## Notes

[2026-07-30T22:41:07Z · sase-bd.9.5] Land-phase (sase-bd.9.5) verification, recorded ahead of the epic close. Reducer, mutation, CLI, doctor and history behavior confirmed against source and the live store: duplicate close is a verified no-op, note appends converge via note_appended, and 'sase bead doctor' reports no projection drift with the expected census unchanged (450 redundant close events across 312 beads, 2 in the last 7 days). The epic's reproduction case sase-b8.8 projects its first close (2026-07-30T16:10:17Z), not the later rewrite. The declared sase-core-rs floor is now honest: pyproject.toml pins >=0.16.0,<0.17.0, and a clean Python 3.12 venv holding only published sase-core-rs==0.16.0 exposes all 230 required bindings (tools/check_sase_core_rs_bindings exit 0), passes tools/smoke_sase_core_rs_telemetry, and reads the live beads sidecar (sase-bd.3) without raising 'unknown variant note_appended' -- so note_appended and bead_doctor_report both ship in the declared minimum. The lost-note restore was approved and ran: beads commit 44648af restored 393 lost note revisions and 'sase bead history --lost-notes' now reports none. 'just symvision' is clean with no stale sase-bd epic-symbol whitelist entries, and plans:202607/bead_close_integrity.md is marked status: done. The close itself is blocked by the descendant guard until epic sase-bd.9 closes; this agent was instructed not to close its parent epic.

[2026-07-30T22:55:45Z · sase-bd.9.land] Closing the parent epic now that its last child, sase-bd.9, is closed -- this was the only thing blocking it (the descendant guard), and the full verification note is already recorded above by sase-bd.9.5. Confirmed by the sase-bd.9 land agent: all eight sase-bd phases plus the sase-bd.9 landing epic are closed; the declared sase-core-rs floor (>=0.16.0,<0.17.0) names a published release containing note_appended and bead_doctor_report and CI's published-core-minimum-smoke lane is green on master HEAD; the lost-note restore ran under explicit user approval (beads commit 44648af, 393 revisions) and 'sase bead history --lost-notes' now reports none, with that outcome finally recorded on sase-bd.8 as the repair phase required; 'sase bead doctor' reports no projection drift with the census unchanged; and plans:202607/bead_close_integrity.md reads status: done.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-bd.1](sase-bd.1.md) | Closed-interval semantics in the event reducer | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-bd.2](sase-bd.2.md) | Verified idempotent close in the mutation layer | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-bd.3](sase-bd.3.md) | A convergent note\_appended event | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-bd.4](sase-bd.4.md) | An honest sase bead close command | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-bd.5](sase-bd.5.md) | Projection drift detection and repair | ✓ closed | medium | 2026-07-30 | 1 | 2 |
| [sase-bd.6](sase-bd.6.md) | Redundant closes and restores in history | ✓ closed | small | 2026-07-30 | 1 | 1 |
| [sase-bd.7](sase-bd.7.md) | Core floor bump, docs, and full check | ✓ closed | small | 2026-07-30 | 1 | 1 |
| [sase-bd.8](sase-bd.8.md) | Repair the live store under an approval gate | ✓ closed | small | 2026-07-30 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-bd: Idempotent bead close-and-publish, then repair the projection [closed]"]
    n1["sase-bd.1: Closed-interval semantics in the event reducer [closed]"]
    n2["sase-bd.2: Verified idempotent close in the mutation layer [closed]"]
    n3["sase-bd.3: A convergent note_appended event [closed]"]
    n4["sase-bd.4: An honest sase bead close command [closed]"]
    n5["sase-bd.5: Projection drift detection and repair [closed]"]
    n6["sase-bd.6: Redundant closes and restores in history [closed]"]
    n7["sase-bd.7: Core floor bump, docs, and full check [closed]"]
    n8["sase-bd.8: Repair the live store under an approval gate [closed]"]
    n9["sase-bd.9: Land bead close integrity — unblock the core release and finish the repair [closed]"]
    n10["sase-bd.9.1: Unblock sase-core master [closed]"]
    n11["sase-bd.9.2: Publish the release containing all four core commits [closed]"]
    n12["sase-bd.9.3: Make the declared core floor honest [closed]"]
    n13["sase-bd.9.4: Put the lost-note restore to the user [closed]"]
    n14["sase-bd.9.5: Close the epic [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n9 --> n10
    n9 --> n11
    n9 --> n12
    n9 --> n13
    n9 --> n14
    n1 -.-> n2
    n1 -.-> n5
    n1 -.-> n6
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n7
    n4 -.-> n7
    n5 -.-> n7
    n6 -.-> n7
    n7 -.-> n8
    n10 -.-> n11
    n11 -.-> n12
    n12 -.-> n14
    n13 -.-> n14
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bd.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bd.1/README.md) | [sase-bd.1](sase-bd.1.md) | 1 |
| [bbugyi200.athena.sase-bd.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bd.2/README.md) | [sase-bd.2](sase-bd.2.md) | 1 |
| [bbugyi200.athena.sase-bd.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bd.3/README.md) | [sase-bd.3](sase-bd.3.md) | 1 |
| [bbugyi200.athena.sase-bd.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bd.4/README.md) | [sase-bd.4](sase-bd.4.md) | 1 |
| [bbugyi200.athena.sase-bd.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bd.5/README.md) | [sase-bd.5](sase-bd.5.md) | 2 |
| [bbugyi200.athena.sase-bd.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bd.6/README.md) | [sase-bd.6](sase-bd.6.md) | 1 |
| [bbugyi200.athena.sase-bd.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bd.7/README.md) | [sase-bd.7](sase-bd.7.md) | 1 |
| [bbugyi200.athena.sase-bd.9.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bd.9.1/README.md) | [sase-bd.9.1](sase-bd.9.1.md) | 1 |
| [bbugyi200.athena.sase-bd.9.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bd.9.3/README.md) | [sase-bd.9.3](sase-bd.9.3.md) | 1 |
| [bbugyi200.athena.sase-bd.9.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bd.9.5/README.md) | [sase-bd.9.5](sase-bd.9.5.md) | 1 |
| [bbugyi200.athena.sase-bd.9.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bd.9.land/README.md) | [sase-bd.9](sase-bd.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@160ff9e`](https://github.com/sase-org/sase-core/commit/160ff9e7616fae351febd676792970e3dd654cc7) | fix(bead): preserve the first close in event reduction | [sase-bd.1](sase-bd.1.md) | 2026-07-30 13:55:34 EDT |
| sase-core | [`sase-core@293ccb2`](https://github.com/sase-org/sase-core/commit/293ccb237ce21b8dd75a04346f32735d5b0b6835) | fix(bead): verify repeated closes before mutation | [sase-bd.2](sase-bd.2.md) | 2026-07-30 14:09:40 EDT |
| sase-core | [`sase-core@81a82d5`](https://github.com/sase-org/sase-core/commit/81a82d5542f1160f24b5aa7314ce32d2732e8952) | feat(bead)!: add convergent note append events | [sase-bd.3](sase-bd.3.md) | 2026-07-30 14:29:21 EDT |
| sase | [`6521dd3`](https://github.com/sase-org/sase/commit/6521dd3c28b95ef49731a154f87ced3c5dc500a7) | feat(bead): label redundant close history | [sase-bd.6](sase-bd.6.md) | 2026-07-30 14:37:48 EDT |
| sase-core | [`sase-core@6468cb9`](https://github.com/sase-org/sase-core/commit/6468cb90b97394159b03ad2465f3f7b1d2b49770) | feat(beads): report projection drift diagnostics | [sase-bd.5](sase-bd.5.md) | 2026-07-30 14:50:04 EDT |
| sase | [`5f682e2`](https://github.com/sase-org/sase/commit/5f682e2b1b0ebb7fb295c8cffef49ba495c70f8c) | fix(beads): report close mutation outcomes honestly | [sase-bd.4](sase-bd.4.md) | 2026-07-30 14:59:42 EDT |
| sase | [`9fdae1e`](https://github.com/sase-org/sase/commit/9fdae1e1e1349d255f0800d3a4cc481d48159c00) | feat(beads): repair stale event projections | [sase-bd.5](sase-bd.5.md) | 2026-07-30 14:59:54 EDT |
| sase | [`5a8dc1c`](https://github.com/sase-org/sase/commit/5a8dc1cbadfcdd15df3c45568b6e5bfb5e217374) | build(deps): require sase-core-rs 0.14.2 | [sase-bd.7](sase-bd.7.md) | 2026-07-30 15:35:03 EDT |
| sase-core | [`sase-core@407965e`](https://github.com/sase-org/sase-core/commit/407965ef793c629511d972e3c30f9a767a1cd898) | fix(bead): satisfy clippy in the doctor reader | [sase-bd.9.1](sase-bd.9.1.md) | 2026-07-30 16:22:53 EDT |
| sase | [`f115e8f`](https://github.com/sase-org/sase/commit/f115e8f7adac806b0545e5718948f01e55ecd1e5) | build(deps): require sase-core-rs 0.15.0 | [sase-bd.9.3](sase-bd.9.3.md) | 2026-07-30 17:06:38 EDT |
| sase--plans | [`sase--plans@aa79404`](https://github.com/sase-org/sase--plans/commit/aa79404fbde555adfd9b9c3bc96214c88ca6b726) | docs(plans): mark bead close integrity plan done | [sase-bd.9.5](sase-bd.9.5.md) | 2026-07-30 18:42:04 EDT |
| sase--plans | [`sase--plans@6a1d8ae`](https://github.com/sase-org/sase--plans/commit/6a1d8aedec49259f1c35a1b178042584b90674e9) | docs(plans): mark bead\_close\_integrity\_landing plan done | [sase-bd.9](sase-bd.9.md) | 2026-07-30 18:57:47 EDT |
