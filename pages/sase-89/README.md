# Bead: sase-89 — Eliminate canonical project-key leaks from human-facing surfaces

[Bead Pages](../README.md) / sase-89

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-20 12:45:58 EDT · **Closed:** 2026-07-20 14:55:31 EDT
**Plan:** [202607/project\_display\_names.md](https://github.com/sase-org/sase--plans/blob/main/202607/project_display_names.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/project_display_names.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/project_display_names.md

<!-- sase:links:end -->

## Description

Make every human-facing project and ChangeSpec label use the configured project display name while preserving canonical directory keys for identity, persistence, paths, joins, filters, and machine-readable contracts.

## Notes

[2026-07-20T19:08:21Z · bryanbugyi34@gmail.com] COMMIT: afebf675

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-89.1](sase-89.1.md) | Establish the identity and display projection contract | ✓ closed | medium | 2026-07-20 | 1 | 1 |
| [sase-89.2](sase-89.2.md) | Repair every Statistics project label | ✓ closed | medium | 2026-07-20 | 1 | 1 |
| [sase-89.3](sase-89.3.md) | Repair and audit the remaining human-facing surfaces | ✓ closed | medium | 2026-07-20 | 1 | 2 |
| [sase-89.4](sase-89.4.md) | Add cross-surface regression coverage and validate the codebase | ✓ closed | medium | 2026-07-20 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-89: Eliminate canonical project-key leaks from human-facing surfaces [closed]"]
    n1["sase-89.1: Establish the identity and display projection contract [closed]"]
    n2["sase-89.2: Repair every Statistics project label [closed]"]
    n3["sase-89.3: Repair and audit the remaining human-facing surfaces [closed]"]
    n4["sase-89.4: Add cross-surface regression coverage and validate the codebase [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-89.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-89.1.md) | [sase-89.1](sase-89.1.md) | 1 |
| [bbugyi200.athena.sase-89.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-89.2.md) | [sase-89.2](sase-89.2.md) | 1 |
| [bbugyi200.athena.sase-89.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-89.3.md) | [sase-89.3](sase-89.3.md) | 2 |
| [bbugyi200.athena.sase-89.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-89.4.md) | [sase-89.4](sase-89.4.md) | 1 |
| [bbugyi200.athena.sase-89.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-89.land/README.md) | [sase-89](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2efe42a`](https://github.com/sase-org/sase/commit/2efe42a1583d70bd3f8c9ca56efd6c048fbb8957) | feat(projects): add immutable display snapshots (sase-89.1) | [sase-89.1](sase-89.1.md) | 2026-07-20 13:08:03 EDT |
| sase | [`e584c89`](https://github.com/sase-org/sase/commit/e584c89df570717429bdc477fdec0f76377d9f64) | feat(stats): render configured project labels (sase-89.2) | [sase-89.2](sase-89.2.md) | 2026-07-20 13:35:57 EDT |
| sase | [`148bbb1`](https://github.com/sase-org/sase/commit/148bbb1cc982f47100bdeb4ba9acd4e78744d08d) | fix(projects): humanize remaining display surfaces (sase-89.3) | [sase-89.3](sase-89.3.md) | 2026-07-20 13:58:37 EDT |
| sase | [`e3af45c`](https://github.com/sase-org/sase/commit/e3af45c7060abb9481e85c2a14c3c99cce74b20a) | fix(stats): retain project display projection helper (sase-89.3) | [sase-89.3](sase-89.3.md) | 2026-07-20 14:01:32 EDT |
| sase | [`e917679`](https://github.com/sase-org/sase/commit/e917679d1d690aa19241fce1d755ac7dba0bce4f) | fix: prevent canonical project keys leaking into displays (sase-89.4) | [sase-89.4](sase-89.4.md) | 2026-07-20 14:47:14 EDT |
| sase--plans | [`sase--plans@717ed75`](https://github.com/sase-org/sase--plans/commit/717ed7526fe3804c64f79a5441cdd51189f80330) | docs: mark project display names epic complete (sase-89) | [sase-89](README.md) | 2026-07-20 15:08:21 EDT |
