# Bead: sase-8z — Model override/edit picker alias ordering and effort-aware selections

[Bead Pages](../README.md) / sase-8z

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8z.land`
**Created:** 2026-07-24 16:42:31 EDT · **Closed:** 2026-07-24 18:51:53 EDT
**Plan:** [202607/model\_override\_effort.md](https://github.com/sase-org/sase--plans/blob/main/202607/model_override_effort.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/model_override_effort.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/model_override_effort.md

<!-- sase:links:end -->

## Description

Model overrides and persistent alias edits present builtin models before all aliases, collect a defaulted reasoning-effort choice, and preserve explicit model or alias effort suffixes through resolution, storage, display, and launch.

## Notes

[2026-07-24T23:48:01Z · bryanbugyi34@gmail.com] COMMIT: 8e0a8cf0

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-8z.1](sase-8z.1.md) | Preserve effort through model references and overrides | ✓ closed | medium | 2026-07-24 | 1 | 2 |
| [sase-8z.2](sase-8z.2.md) | Reuse the effort chooser in model override/edit flows | ✓ closed | medium | 2026-07-24 | 1 | 1 |
| [sase-8z.3](sase-8z.3.md) | Visual integration and full validation | ✓ closed | small | 2026-07-24 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-8z: Model override/edit picker alias ordering and effort-aware selections [closed]"]
    n1["sase-8z.1: Preserve effort through model references and overrides [closed]"]
    n2["sase-8z.2: Reuse the effort chooser in model override/edit flows [closed]"]
    n3["sase-8z.3: Visual integration and full validation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8z.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8z.1/README.md) | [sase-8z.1](sase-8z.1.md) | 2 |
| [bbugyi200.athena.sase-8z.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8z.2/README.md) | [sase-8z.2](sase-8z.2.md) | 1 |
| [bbugyi200.athena.sase-8z.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8z.3/README.md) | [sase-8z.3](sase-8z.3.md) | 1 |
| [bbugyi200.athena.sase-8z.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8z.land/README.md) | [sase-8z](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@77c88ac`](https://github.com/sase-org/sase-core/commit/77c88acdbf9decf72624f93f4a052d16b2a72375) | test: cover effort suffixes on alias references (sase-8z.1) | [sase-8z.1](sase-8z.1.md) | 2026-07-24 17:09:48 EDT |
| sase | [`4457a87`](https://github.com/sase-org/sase/commit/4457a87c4290fa08751ac6e9c161b87fce2f3831) | feat: preserve effort through model aliases and overrides (sase-8z.1) | [sase-8z.1](sase-8z.1.md) | 2026-07-24 17:10:51 EDT |
| sase | [`28c5c86`](https://github.com/sase-org/sase/commit/28c5c86d274f1fbdfb47f3b001384f419f5ab027) | feat(tui): preserve effort in model picker flows (sase-8z.2) | [sase-8z.2](sase-8z.2.md) | 2026-07-24 17:52:38 EDT |
| sase | [`7dd50f2`](https://github.com/sase-org/sase/commit/7dd50f2f277a44ff5790cc396500a54ce916cde6) | test: add model picker visual coverage (sase-8z.3) | [sase-8z.3](sase-8z.3.md) | 2026-07-24 18:30:58 EDT |
| sase--plans | [`sase--plans@27aba8c`](https://github.com/sase-org/sase--plans/commit/27aba8c97fceb72fb59bf5eb907d414e997cac42) | docs: mark model override effort plan done (sase-8z) | [sase-8z](README.md) | 2026-07-24 19:48:06 EDT |
