# Bead: sase-8w — Add xsmall and xlarge epic phase sizes

[Bead Pages](../README.md) / sase-8w

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8w.land`
**Created:** 2026-07-23 17:38:11 EDT · **Closed:** 2026-07-23 21:36:43 EDT
**Plan:** [202607/phase\_sizes.md](https://github.com/sase-org/sase--plans/blob/main/202607/phase_sizes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/phase_sizes.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/phase_sizes.md

<!-- sase:links:end -->

## Description

Epic plans can declare `xsmall` and `xlarge` phases end to end — validated and persisted, model-routed through new phase-worker aliases, `#plan`-gated correctly, beautifully displayed everywhere phase sizes appear, and documented with clear authoring guidance for when to reach for each of the five sizes.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-8w.1](sase-8w.1.md) | Core phase-size support in sase-core | ✓ closed | medium | 2026-07-23 | 1 | 1 |
| [sase-8w.2](sase-8w.2.md) | Model-alias ladder and phase-worker routing | ✓ closed | medium | 2026-07-23 | 1 | 1 |
| [sase-8w.3](sase-8w.3.md) | Python phase-size domain and prompt routing | ✓ closed | medium | 2026-07-23 | 1 | 1 |
| [sase-8w.4](sase-8w.4.md) | Five-size phase presentation | ✓ closed | medium | 2026-07-23 | 1 | 1 |
| [sase-8w.5](sase-8w.5.md) | Authoring guidance and explanation text | ✓ closed | small | 2026-07-23 | 1 | 1 |
| [sase-8w.6](sase-8w.6.md) | End-to-end verification | ✓ closed | small | 2026-07-23 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-8w: Add xsmall and xlarge epic phase sizes [closed]"]
    n1["sase-8w.1: Core phase-size support in sase-core [closed]"]
    n2["sase-8w.2: Model-alias ladder and phase-worker routing [closed]"]
    n3["sase-8w.3: Python phase-size domain and prompt routing [closed]"]
    n4["sase-8w.4: Five-size phase presentation [closed]"]
    n5["sase-8w.5: Authoring guidance and explanation text [closed]"]
    n6["sase-8w.6: End-to-end verification [closed]"]
    n7["sase-8w.7: Finish and land five-size epic phase support [closed]"]
    n8["sase-8w.7.1: Wire legacy SQLite phase-size relaxation [closed]"]
    n9["sase-8w.7.2: Reconcile five-size public documentation [closed]"]
    n10["sase-8w.7.3: Verify and land sase-8w [closed]"]
    n11["sase-8w.7.4: Finish and land the five-size phase-size epics [closed]"]
    n12["sase-8w.7.4.1: Reconcile the remaining records and public guidance [closed]"]
    n13["sase-8w.7.4.2: Reverify integration and land both epics [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n7 --> n8
    n7 --> n9
    n7 --> n10
    n7 --> n11
    n11 --> n12
    n11 --> n13
    n1 -.-> n3
    n1 -.-> n5
    n1 -.-> n6
    n2 -.-> n3
    n2 -.-> n5
    n2 -.-> n6
    n3 -.-> n4
    n3 -.-> n5
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n6
    n8 -.-> n10
    n9 -.-> n10
    n12 -.-> n13
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8w.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8w.1/README.md) | [sase-8w.1](sase-8w.1.md) | 1 |
| [bbugyi200.athena.sase-8w.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8w.2/README.md) | [sase-8w.2](sase-8w.2.md) | 1 |
| [bbugyi200.athena.sase-8w.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8w.3/README.md) | [sase-8w.3](sase-8w.3.md) | 1 |
| [bbugyi200.athena.sase-8w.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8w.4/README.md) | [sase-8w.4](sase-8w.4.md) | 1 |
| [bbugyi200.athena.sase-8w.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8w.5/README.md) | [sase-8w.5](sase-8w.5.md) | 1 |
| [bbugyi200.athena.sase-8w.7.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8w.7.1/README.md) | [sase-8w.7.1](sase-8w.7.1.md) | 2 |
| [bbugyi200.athena.sase-8w.7.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8w.7.2/README.md) | [sase-8w.7.2](sase-8w.7.2.md) | 1 |
| [bbugyi200.athena.sase-8w.7.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8w.7.3/README.md) | [sase-8w.7.3](sase-8w.7.3.md) | 1 |
| [bbugyi200.athena.sase-8w.7.4.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8w.7.4.1/README.md) | [sase-8w.7.4.1](sase-8w.7.4.1.md) | 1 |
| [bbugyi200.athena.sase-8w.7.4.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8w.7.4.2/README.md) | [sase-8w.7.4.2](sase-8w.7.4.2.md) | 1 |
| [bbugyi200.athena.sase-8w.7.4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8w.7.4.land.md) | [sase-8w.7.4](sase-8w.7.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@f9d9c37`](https://github.com/sase-org/sase-core/commit/f9d9c37a452602a9021c5170892e94346f302390) | feat: support xsmall and xlarge phase sizes (sase-8w.1) | [sase-8w.1](sase-8w.1.md) | 2026-07-23 17:51:06 EDT |
| sase | [`18ca7cb`](https://github.com/sase-org/sase/commit/18ca7cb9684c5b24ca311b6a8e8f8706a3a13f85) | feat: expand phase-worker model alias ladder (sase-8w.2) | [sase-8w.2](sase-8w.2.md) | 2026-07-23 18:03:24 EDT |
| sase | [`a5c5d03`](https://github.com/sase-org/sase/commit/a5c5d0398e31032622ca93624fddc95d8a1bcc58) | feat(bead): support extended phase sizes (sase-8w.3) | [sase-8w.3](sase-8w.3.md) | 2026-07-23 18:18:40 EDT |
| sase | [`39f90d3`](https://github.com/sase-org/sase/commit/39f90d3764eb050ae869f711a62e36f467874d64) | feat(plan): document five phase sizes in --explain text (sase-8w.5) | [sase-8w.5](sase-8w.5.md) | 2026-07-23 18:26:05 EDT |
| sase | [`f19e031`](https://github.com/sase-org/sase/commit/f19e031dd1aebbb6ebb1b86fd4385f02d91c5901) | feat(tui): present all five phase sizes (sase-8w.4) | [sase-8w.4](sase-8w.4.md) | 2026-07-23 18:33:32 EDT |
| sase | [`39c9fe7`](https://github.com/sase-org/sase/commit/39c9fe7dca53caf21b23e86049efeb346219d4ff) | docs: reconcile manuals with five-size phase routing (sase-8w.7.2) | [sase-8w.7.2](sase-8w.7.2.md) | 2026-07-23 19:25:32 EDT |
| sase-core | [`sase-core@32a146d`](https://github.com/sase-org/sase-core/commit/32a146df0ce75d4c5c57c792805789cdb492e156) | fix(bead): expose legacy size constraint migration (sase-8w.7.1) | [sase-8w.7.1](sase-8w.7.1.md) | 2026-07-23 19:35:30 EDT |
| sase | [`b638df3`](https://github.com/sase-org/sase/commit/b638df32f1709b59c8c3bed44f6d37abe9b227d3) | fix(bead): relax legacy phase size constraints (sase-8w.7.1) | [sase-8w.7.1](sase-8w.7.1.md) | 2026-07-23 19:35:57 EDT |
| sase | [`c2fd043`](https://github.com/sase-org/sase/commit/c2fd0433617be4862dc33c2e883646f8be30931b) | test(tui): tolerate commits pane preview timing (sase-8w.7.3) | [sase-8w.7.3](sase-8w.7.3.md) | 2026-07-23 20:21:23 EDT |
| sase | [`4c3fde9`](https://github.com/sase-org/sase/commit/4c3fde93ece244e409c9514f390b18e8e166f1c9) | docs: reconcile phase-size guidance (sase-8w.7.4.1) | [sase-8w.7.4.1](sase-8w.7.4.1.md) | 2026-07-23 20:46:47 EDT |
| sase | [`f22a49f`](https://github.com/sase-org/sase/commit/f22a49f0dca472f0a99992841be4e62b939a9116) | test: stabilize family relaunch async waits (sase-8w.7.4.2) | [sase-8w.7.4.2](sase-8w.7.4.2.md) | 2026-07-23 21:07:02 EDT |
| sase-core | [`sase-core@765d784`](https://github.com/sase-org/sase-core/commit/765d7842af6566218ad5973909150b01d145c3a5) | fix(plan): describe phase-size alias routing (sase-8w.7.4) | [sase-8w.7.4](sase-8w.7.4.md) | 2026-07-23 21:24:18 EDT |
| sase--plans | [`sase--plans@4e2698a`](https://github.com/sase-org/sase--plans/commit/4e2698a533d612e090ff069b77af5a8c4401e4f1) | docs(plans): complete phase-size epic chain (sase-8w.7.4) | [sase-8w.7.4](sase-8w.7.4.md) | 2026-07-23 21:38:13 EDT |
