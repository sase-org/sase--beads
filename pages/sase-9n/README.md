# Bead: sase-9n — Name toobig\_split agents with the \`@\` template suffix instead of a path hash

[Bead Pages](../README.md) / sase-9n

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-9n.land`
**Created:** 2026-07-25 12:59:12 EDT · **Closed:** 2026-07-25 16:12:12 EDT
**Plan:** [202607/toobig\_split\_at\_names.md](https://github.com/sase-org/sase--plans/blob/main/202607/toobig_split_at_names.md)

## Previously Closed

> ↺ Closed 2026-07-25T18:28:58Z · (unrecorded)
>
> (none)
>
> Reopened 2026-07-25T18:30:11Z by a status update

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/toobig_split_at_names.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/toobig_split_at_names.md

<!-- sase:links:end -->

## Description

Agents proposed by the `toobig_split` chop are named `split_file.<full_dotted_module>.@` (rendered as `<clan>.split_file.<module>.0`) instead of `split_file.<truncated_module>.<8-hex-hash>`, which requires SASE to support one `@` template marker in a chop proposal's `clan` and another in its `agent_name`.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-9n.1](sase-9n.1.md) | Allow one template marker in each of a chop proposal's clan and member | ✓ closed | small | 2026-07-25 | 1 | 1 |
| [sase-9n.2](sase-9n.2.md) | Allocate chop member template tokens inside the concrete clan | ✓ closed | medium | 2026-07-25 | 0 | 1 |
| [sase-9n.3](sase-9n.3.md) | Emit \`split\_file.\<full\_module\>.@\` member names from the toobig\_split chop | ✓ closed | small | 2026-07-25 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-9n: Name toobig_split agents with the `@` template suffix instead of a path hash [closed]"]
    n1["sase-9n.1: Allow one template marker in each of a chop proposal's clan and member [closed]"]
    n2["sase-9n.2: Allocate chop member template tokens inside the concrete clan [closed]"]
    n3["sase-9n.3: Emit `split_file.&lt;full_module&gt;.@` member names from the toobig_split chop [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-9n.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9n.1/README.md) | [sase-9n.1](sase-9n.1.md) | 1 |
| [bbugyi200.athena.sase-9n.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9n.land/README.md) | [sase-9n](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@5372a48`](https://github.com/sase-org/sase-core/commit/5372a4877fc970222311f1a3b4a734b85c83208b) | feat(axe\_chop): allow one template marker in each of a chop clan and member (sase-9n.1) | [sase-9n.1](sase-9n.1.md) | 2026-07-25 13:06:22 EDT |
| sase | [`f15d02d`](https://github.com/sase-org/sase/commit/f15d02d03a81e74931151400b52bcb4eaedf6e7f) | feat: planner-member-tokens (sase-9n.2) | [sase-9n.2](sase-9n.2.md) | 2026-07-25 13:53:51 EDT |
| sase | [`4b9a5be`](https://github.com/sase-org/sase/commit/4b9a5bec2bf492792020be3fb71ef61a9a48a0a5) | docs: document templated chop member names in the plugin guide (sase-9n) | [sase-9n](README.md) | 2026-07-25 16:14:06 EDT |
| sase--plans | [`sase--plans@7b8128e`](https://github.com/sase-org/sase--plans/commit/7b8128ee3409d3d4ccfa5b7c5feea063c478298b) | docs: mark the toobig\_split @-names plan done (sase-9n) | [sase-9n](README.md) | 2026-07-25 16:15:13 EDT |
