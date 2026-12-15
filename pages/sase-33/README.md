# Bead: sase-33 — Change Project Spec Extension From .gp To .sase

[Bead Pages](../README.md) / sase-33

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-12 09:48:41 EDT · **Closed:** 2026-05-12 12:22:40 EDT
**Plan:** [202605/project\_spec\_extension\_sase.md](https://github.com/sase-org/sase--plans/blob/main/202605/project_spec_extension_sase.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202605/project_spec_extension_sase.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202605/project_spec_extension_sase.md

<!-- sase:links:end -->

## Notes

[2026-05-12T13:48:41Z · bryanbugyi34@gmail.com] COMMIT: 2785ed28

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-33.1](sase-33.1.md) | Phase 1: Shared Project Spec Path Contract | ✓ closed | small | 2026-05-12 | 0 | 1 |
| [sase-33.2](sase-33.2.md) | Phase 2: Main Repo Runtime Path Migration | ✓ closed | small | 2026-05-12 | 0 | 1 |
| [sase-33.3](sase-33.3.md) | Phase 3: Main Repo TUI, Workflow, Tests, And User Docs | ✓ closed | small | 2026-05-12 | 0 | 1 |
| [sase-33.4](sase-33.4.md) | Phase 4: Rust Core Full Migration | ✓ closed | small | 2026-05-12 | 0 | 1 |
| [sase-33.5](sase-33.5.md) | Phase 5: Maintained Plugin Repos | ✓ closed | small | 2026-05-12 | 0 | 0 |
| [sase-33.6](sase-33.6.md) | Phase 6: Cross-Repo Verification And Cleanup | ✓ closed | small | 2026-05-12 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-33: Change Project Spec Extension From .gp To .sase [closed]"]
    n1["sase-33.1: Phase 1: Shared Project Spec Path Contract [closed]"]
    n2["sase-33.2: Phase 2: Main Repo Runtime Path Migration [closed]"]
    n3["sase-33.3: Phase 3: Main Repo TUI, Workflow, Tests, And User Docs [closed]"]
    n4["sase-33.4: Phase 4: Rust Core Full Migration [closed]"]
    n5["sase-33.5: Phase 5: Maintained Plugin Repos [closed]"]
    n6["sase-33.6: Phase 6: Cross-Repo Verification And Cleanup [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`bb3c05f`](https://github.com/sase-org/sase/commit/bb3c05f1c2e79af350e2bb62330559c74eccf7be) | feat: add shared project spec path helpers (sase-33.1) | [sase-33.1](sase-33.1.md) | 2026-05-12 10:37:28 EDT |
| sase | [`55a961a`](https://github.com/sase-org/sase/commit/55a961a40b09ca1a2963d3dd81d7dabb8bc79f45) | feat: migrate main-repo runtime to .sase project specs (sase-33.2) | [sase-33.2](sase-33.2.md) | 2026-05-12 10:58:16 EDT |
| sase | [`88bd937`](https://github.com/sase-org/sase/commit/88bd937b93a6f0f086eff832d3f1a2ca21c17ac9) | feat: finish .sase migration for TUI, tests, and docs (sase-33.3) | [sase-33.3](sase-33.3.md) | 2026-05-12 11:30:18 EDT |
| sase-core | [`sase-core@e794c2b`](https://github.com/sase-org/sase-core/commit/e794c2bec923133d1eec0fc9b3e7b6bf3fcafe44) | feat: migrate Rust core to canonical .sase project spec extension (sase-33.4) | [sase-33.4](sase-33.4.md) | 2026-05-12 11:44:57 EDT |
| sase | [`f1e917c`](https://github.com/sase-org/sase/commit/f1e917c298729b9f08838ada4ff1eecdc0303bdd) | chore: Add SDD prompt and plan for phase5\_plugin\_sase\_migration (sase-33) | [sase-33](README.md) | 2026-05-12 12:08:50 EDT |
