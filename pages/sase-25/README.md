# Bead: sase-25 — Remove Recent Artifact Panel And Unified Artifact Graph

[Bead Pages](../README.md) / sase-25

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-06 02:53:17 EDT
**Plan:** [202605/remove\_recent\_artifact\_panel.md](https://github.com/sase-org/sase--plans/blob/main/202605/remove_recent_artifact_panel.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202605/remove_recent_artifact_panel.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202605/remove_recent_artifact_panel.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-25.1](sase-25.1.md) | Phase 1: Authoritative Removal Map | ✓ closed | small | 2026-05-06 | 0 | 1 |
| [sase-25.2](sase-25.2.md) | Phase 2: Remove Rust Unified Artifact Graph From ../sase-core | ✓ closed | small | 2026-05-06 | 0 | 0 |
| [sase-25.3](sase-25.3.md) | Phase 3: Remove Python Artifact CLI, Facade, Docs, Skill Source, And Perf Harness From This Repo | ✓ closed | small | 2026-05-06 | 0 | 0 |
| [sase-25.4](sase-25.4.md) | Phase 4: Remove Textual Artifact Panel, Indicators, And Restore Legacy A Behavior | ✓ closed | small | 2026-05-06 | 0 | 1 |
| [sase-25.5](sase-25.5.md) | Phase 5: Remove Runtime Metadata And Watcher Hooks That Feed The Unified Graph | ✓ closed | small | 2026-05-06 | 0 | 1 |
| [sase-25.6](sase-25.6.md) | Phase 6: Remove Deployed Skill Files From Chezmoi | ✓ closed | small | 2026-05-06 | 0 | 1 |
| [sase-25.7](sase-25.7.md) | Phase 7: Remove SDD Plans, Prompts, Research, Tales, Perf Artifacts, And Bead Records | ✓ closed | small | 2026-05-06 | 0 | 1 |
| [sase-25.8](sase-25.8.md) | Phase 8: Cross-Repo Final Sweep And Integration Gate | ✓ closed | small | 2026-05-06 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-25: Remove Recent Artifact Panel And Unified Artifact Graph [closed]"]
    n1["sase-25.1: Phase 1: Authoritative Removal Map [closed]"]
    n2["sase-25.2: Phase 2: Remove Rust Unified Artifact Graph From ../sase-core [closed]"]
    n3["sase-25.3: Phase 3: Remove Python Artifact CLI, Facade, Docs, Skill Source, And Perf Harness From This Repo [closed]"]
    n4["sase-25.4: Phase 4: Remove Textual Artifact Panel, Indicators, And Restore Legacy A Behavior [closed]"]
    n5["sase-25.5: Phase 5: Remove Runtime Metadata And Watcher Hooks That Feed The Unified Graph [closed]"]
    n6["sase-25.6: Phase 6: Remove Deployed Skill Files From Chezmoi [closed]"]
    n7["sase-25.7: Phase 7: Remove SDD Plans, Prompts, Research, Tales, Perf Artifacts, And Bead Records [closed]"]
    n8["sase-25.8: Phase 8: Cross-Repo Final Sweep And Integration Gate [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
    n1 -.-> n6
    n2 -.-> n7
    n3 -.-> n7
    n4 -.-> n7
    n5 -.-> n7
    n6 -.-> n7
    n7 -.-> n8
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`13eec93`](https://github.com/sase-org/sase/commit/13eec932b5a21f7690be6f0dc2c82d3d5b00e601) | chore: map artifact panel removal scope (sase-25.1) | [sase-25.1](sase-25.1.md) | 2026-05-06 03:04:59 EDT |
| sase | [`c1926d4`](https://github.com/sase-org/sase/commit/c1926d458475e2899a165c7484c4cc165265f0fa) | chore: close deployed artifact skill bead (sase-25.6) | [sase-25.6](sase-25.6.md) | 2026-05-06 03:10:00 EDT |
| sase | [`e8b4930`](https://github.com/sase-org/sase/commit/e8b4930237c1f3a03ba5f51c99bc8e1701d39c02) | ref: remove artifact graph runtime metadata hooks (sase-25.5) | [sase-25.5](sase-25.5.md) | 2026-05-06 03:19:36 EDT |
| sase | [`3d0b755`](https://github.com/sase-org/sase/commit/3d0b75597d521cd605160ecc0b422be229f162be) | feat: remove TUI artifact panel (sase-25.4) | [sase-25.4](sase-25.4.md) | 2026-05-06 03:25:50 EDT |
| sase | [`6906585`](https://github.com/sase-org/sase/commit/6906585197b4033395a96ec44ad89cc84ff0bbe6) | chore: remove historical artifact SDD records (sase-25.7) | [sase-25.7](sase-25.7.md) | 2026-05-06 03:35:02 EDT |
| sase | [`9c5cc42`](https://github.com/sase-org/sase/commit/9c5cc425d678bf4c9ca17436788ba4bff75ab8e8) | chore: complete artifact panel removal gate (sase-25.8) | [sase-25.8](sase-25.8.md) | 2026-05-06 03:42:05 EDT |
