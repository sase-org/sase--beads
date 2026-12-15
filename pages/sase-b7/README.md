# Bead: sase-b7 — Make artifact capture mean authorship and stop copying what version control stores

[Bead Pages](../README.md) / sase-b7

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-b7.land`
**Created:** 2026-07-30 08:52:41 EDT · **Closed:** 2026-07-30 11:50:22 EDT
**Plan:** [202607/vcs\_backed\_artifact\_capture.md](https://github.com/sase-org/sase--plans/blob/main/202607/vcs_backed_artifact_capture.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/vcs_backed_artifact_capture.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/vcs_backed_artifact_capture.md

<!-- sase:links:end -->

## Description

Automatic artifact capture keeps bytes only for files an agent authored that version control cannot reproduce. Files that version control can reproduce get a byte-free record carrying repo, commit, and path provenance, and every reader — CLI, Files pane, and prompt `@`-ref expansion — can still get their exact content on demand.

## Notes

[2026-07-30T15:50:22Z · pf] Verified all five phases against the source and the epic's landed commits: byte-free Rust records/materialization, capture policy and finalization wiring, CLI/prompt/Files readers, and docs/configuration. Regenerated and deployed sase_artifact_file to all provider targets; sase validate reports init skills --check clean. Closed the remaining ACE read-surface gaps: marked Copy-as uses cached snapshot view modes, Copy-as and picker path/contents materialize VCS rows off-thread through one shared entry point, the prompt-panel ARTIFACTS list retains VCS-backed rows without inline I/O, Files filtering matches vcs_relpath, and malformed byte-free rows dedupe by id. Verified with just install, 66 focused modal/artifact tests, the full suite (24,271 passed, 7 skipped), and clean formatting/Ruff/mypy/Symvision/toobig stages; unrelated plan-link validation errors were left untouched.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-b7.1](sase-b7.1.md) | Rust core: VCS-backed records and on-demand materialization | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-b7.2](sase-b7.2.md) | Capture policy — the authorship and version-control decision | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-b7.3](sase-b7.3.md) | Python record, doctor, and read surfaces | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-b7.4](sase-b7.4.md) | Wire the policy into finalization capture | ✓ closed | small | 2026-07-30 | 1 | 1 |
| [sase-b7.5](sase-b7.5.md) | Docs, skill, and configuration reference | ✓ closed | small | 2026-07-30 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-b7: Make artifact capture mean authorship and stop copying what version control stores [closed]"]
    n1["sase-b7.1: Rust core: VCS-backed records and on-demand materialization [closed]"]
    n2["sase-b7.2: Capture policy — the authorship and version-control decision [closed]"]
    n3["sase-b7.3: Python record, doctor, and read surfaces [closed]"]
    n4["sase-b7.4: Wire the policy into finalization capture [closed]"]
    n5["sase-b7.5: Docs, skill, and configuration reference [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-b7.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b7.1/README.md) | [sase-b7.1](sase-b7.1.md) | 1 |
| [bbugyi200.athena.sase-b7.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b7.2/README.md) | [sase-b7.2](sase-b7.2.md) | 1 |
| [bbugyi200.athena.sase-b7.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b7.3/README.md) | [sase-b7.3](sase-b7.3.md) | 1 |
| [bbugyi200.athena.sase-b7.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b7.4/README.md) | [sase-b7.4](sase-b7.4.md) | 1 |
| [bbugyi200.athena.sase-b7.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b7.5/README.md) | [sase-b7.5](sase-b7.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d309f95`](https://github.com/sase-org/sase/commit/d309f95370d8ecd8bda05e89b3e80057d3d6ca94) | feat: add authorship-aware artifact capture policy | [sase-b7.2](sase-b7.2.md) | 2026-07-30 09:18:52 EDT |
| sase-core | [`sase-core@ee287b0`](https://github.com/sase-org/sase-core/commit/ee287b0523c8d611e9ce7935fc2a534287b7b104) | feat!: materialize VCS-backed artifact files | [sase-b7.1](sase-b7.1.md) | 2026-07-30 09:22:25 EDT |
| sase | [`c9edec5`](https://github.com/sase-org/sase/commit/c9edec56145a050d89ed18911c27f90831e7a9dc) | feat(artifacts): materialize VCS-backed files on demand | [sase-b7.3](sase-b7.3.md) | 2026-07-30 09:48:54 EDT |
| sase | [`94daa1e`](https://github.com/sase-org/sase/commit/94daa1ebdcff2d3adf11c24599d04807f8a5a03a) | feat(artifacts): wire VCS-backed default capture | [sase-b7.4](sase-b7.4.md) | 2026-07-30 10:20:33 EDT |
| sase | [`658e576`](https://github.com/sase-org/sase/commit/658e57696301cdab8119f77ef0ec1cd4fda16037) | docs(artifacts): document VCS-backed artifact files | [sase-b7.5](sase-b7.5.md) | 2026-07-30 10:33:01 EDT |
