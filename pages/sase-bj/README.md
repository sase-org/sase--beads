# Bead: sase-bj — Reject non-conventional commit subjects in sase commit

[Bead Pages](../README.md) / sase-bj

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bj.land`
**Created:** 2026-07-31 07:14:05 EDT · **Closed:** 2026-07-31 10:16:58 EDT
**Plan:** [202607/conventional\_commit\_subject\_gate.md](https://github.com/sase-org/sase--plans/blob/main/202607/conventional_commit_subject_gate.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/conventional_commit_subject_gate.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/conventional_commit_subject_gate.md

<!-- sase:links:end -->

## Description

`sase commit` refuses to create a commit, proposal, or pull request whose subject line is not a Conventional Commit, printing an actionable error that tells the agent exactly how to rewrite it, while staying lenient enough that legitimate subjects, merge/revert/fixup subjects, and projects that opt out are never blocked.

## Notes

[2026-07-31T14:18:17Z · bryanbugyi34@gmail.com] Follow-up cleanup note: the previous close note accidentally embedded shell command substitution while quoting; this run is now superseded by this summary. Post-close verification results are: child beads sase-bj.1-.4 are closed done, `sase bead close` completed (done), `just symvision` is green, `sase skill init --check` is green, `sase plan links validate` is green, and `sase/repos/plans/202607/conventional_commit_subject_gate.md` is now `status: done`.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-bj.1](sase-bj.1.md) | Conventional-subject grammar in the Rust core | ✓ closed | medium | 2026-07-31 | 1 | 1 |
| [sase-bj.2](sase-bj.2.md) | Python facade, policy config, and shared header helper | ✓ closed | small | 2026-07-31 | 1 | 2 |
| [sase-bj.3](sase-bj.3.md) | Reject invalid subjects in CommitWorkflow | ✓ closed | medium | 2026-07-31 | 1 | 1 |
| [sase-bj.4](sase-bj.4.md) | Document the gate and guard against type-list drift | ✓ closed | small | 2026-07-31 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-bj: Reject non-conventional commit subjects in sase commit [closed]"]
    n1["sase-bj.1: Conventional-subject grammar in the Rust core [closed]"]
    n2["sase-bj.2: Python facade, policy config, and shared header helper [closed]"]
    n3["sase-bj.3: Reject invalid subjects in CommitWorkflow [closed]"]
    n4["sase-bj.4: Document the gate and guard against type-list drift [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bj.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bj.1/README.md) | [sase-bj.1](sase-bj.1.md) | 1 |
| [bbugyi200.athena.sase-bj.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bj.2/README.md) | [sase-bj.2](sase-bj.2.md) | 2 |
| [bbugyi200.athena.sase-bj.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bj.3/README.md) | [sase-bj.3](sase-bj.3.md) | 1 |
| [bbugyi200.athena.sase-bj.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bj.4/README.md) | [sase-bj.4](sase-bj.4.md) | 1 |
| [bbugyi200.athena.sase-bj.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-bj.land.md) | [sase-bj](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d8cb1e2`](https://github.com/sase-org/sase-core/commit/d8cb1e2d116b994d04749fd3904c084b7e250f8b) | feat(commit): parse conventional commit subjects | [sase-bj.1](sase-bj.1.md) | 2026-07-31 07:22:24 EDT |
| sase | [`748b617`](https://github.com/sase-org/sase/commit/748b617c0b060a20861331e8b65b6d3725fbcf44) | feat(commit): add commit subject validation policy | [sase-bj.2](sase-bj.2.md) | 2026-07-31 08:05:48 EDT |
| sase-core | [`sase-core@6b52cb0`](https://github.com/sase-org/sase-core/commit/6b52cb00fb3bea42ba7e6ba6582b2d331cff6ae5) | fix(commit): classify empty subject descriptions | [sase-bj.2](sase-bj.2.md) | 2026-07-31 08:13:48 EDT |
| sase | [`8472192`](https://github.com/sase-org/sase/commit/84721922edb8209904588698dc3068b09e6a3109) | feat(commit)!: reject invalid conventional subjects | [sase-bj.3](sase-bj.3.md) | 2026-07-31 08:42:45 EDT |
| sase | [`2f565d0`](https://github.com/sase-org/sase/commit/2f565d0be3ba54489a50982aab93964990ec1df0) | docs(commit): document the conventional subject gate | [sase-bj.4](sase-bj.4.md) | 2026-07-31 09:22:37 EDT |
| sase | [`9a6b203`](https://github.com/sase-org/sase/commit/9a6b20390e44b2b2dec6c546d2bf241b174021f4) | fix(commit): apply conventional subject gate updates | [sase-bj](README.md) | 2026-07-31 10:19:48 EDT |
| sase--plans | [`sase--plans@a4c3c8d`](https://github.com/sase-org/sase--plans/commit/a4c3c8d816bfe8318f635b4204c005a666c30409) | docs: mark conventional subject gate plans done | [sase-bj](README.md) | 2026-07-31 10:23:42 EDT |
