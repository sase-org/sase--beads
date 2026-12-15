# Bead: sase-ek — \`@commit:\` completion stops offering SDD sidecar commits

[Bead Pages](../README.md) / sase-ek

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.si](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.si/README.md) · **Assignee:** `sase-ek.land`
**Created:** 2026-08-03 06:31:59 EDT · **Closed:** 2026-08-03 09:59:26 EDT
**Plan:** [202608/commit\_completion\_excludes\_sidecars.md](https://github.com/sase-org/sase--plans/blob/main/202608/commit_completion_excludes_sidecars.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/commit_completion_excludes_sidecars.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/commit_completion_excludes_sidecars.md

<!-- sase:links:end -->

## Description

`@commit:` completion — in the ACE prompt bar and in every LSP editor — offers only commits from repositories a human writes code in. SDD sidecar repositories (`plans`, `beads`, `agents`, `research`) contribute no completion rows, while a `@commit:<sidecar>@<sha>` reference typed in full still resolves at launch exactly as it does today.

## Notes

[2026-08-03T13:59:26Z · sase-ek.land] Closed epic after verifying all children are done and the note audit found no PROPOSED FOLLOW-UP entries. Phase provenance: Rust core phase commit 3aa9d2a is contained in tag v0.17.14, and host phase commit 70410a05b carried RepoRecord.kind through prompt-bar/LSP context and explicit sidecar resolution coverage. Land cleanup fixed the reviewed Rust acceptance omissions by adding a named sidecar kind constant, repository_is_sdd_sidecar predicate, non-sidecar commit-inventory documentation, and an explicit empty/primary/linked/external-vs-sidecar test matrix; cargo fmt --all --check and cargo test -p sase_core passed. PyPI serves sase-core-rs 0.17.14 from the 2026-08-03T11:17Z upload, and pyproject.toml plus uv.lock now require/select 0.17.14. Focused post-bump tests passed 9/9, confirming sidecar completion rows are absent and explicit sidecar commit references still resolve; final default just check passed. The approved later-commit integration scan found no duplicate/conflicting host or Rust work, and unrelated flakes encountered during verification were corroborated on existing tasks sase-e2 and sase-ct.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-ek.1](sase-ek.1.md) | Repository kind on the wire, sidecars skipped in commit enumeration | ✓ closed | small | 2026-08-03 | 1 | 1 |
| [sase-ek.2](sase-ek.2.md) | The host labels each repository and proves both surfaces agree | ✓ closed | small | 2026-08-03 | 1 | 1 |
| [sase-ek.3](sase-ek.3.md) | Raise the published sase-core-rs floor | ✓ closed | small | 2026-08-03 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-ek: `@commit:` completion stops offering SDD sidecar commits [closed]"]
    n1["sase-ek.1: Repository kind on the wire, sidecars skipped in commit enumeration [closed]"]
    n2["sase-ek.2: The host labels each repository and proves both surfaces agree [closed]"]
    n3["sase-ek.3: Raise the published sase-core-rs floor [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ek.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ek.1/README.md) | [sase-ek.1](sase-ek.1.md) | 1 |
| [bbugyi200.athena.sase-ek.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ek.2/README.md) | [sase-ek.2](sase-ek.2.md) | 1 |
| [bbugyi200.athena.sase-ek.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-ek.land.md) | [sase-ek](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@3aa9d2a`](https://github.com/sase-org/sase-core/commit/3aa9d2a111b9cf0fe33fa1813b19491ce8bf8821) | fix(editor): exclude sidecar commits from artifact inventory | [sase-ek.1](sase-ek.1.md) | 2026-08-03 06:51:44 EDT |
| sase | [`70410a0`](https://github.com/sase-org/sase/commit/70410a05b1a6250bbe6adb86c41a65cbef827e9b) | feat(artifact-refs): propagate repository kind into wire form and parity test | [sase-ek.2](sase-ek.2.md) | 2026-08-03 07:08:56 EDT |
