# Bead: sase-7o — Fold %tribe and the family form into %id kwargs

[Bead Pages](../README.md) / sase-7o

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-19 15:40:38 EDT · **Closed:** 2026-07-19 18:11:14 EDT
**Plan:** [202607/id\_kwargs\_tribe\_family.md](https://github.com/sase-org/sase--plans/blob/main/202607/id_kwargs_tribe_family.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/id_kwargs_tribe_family.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/id_kwargs_tribe_family.md

<!-- sase:links:end -->

## Description

The standalone %tribe|%t directive is removed and the two-positional %id family form is replaced by kwargs on %id: %id(bar, family=foo) creates family member foo--bar, %id(tribe=<t>) tribe-tags an auto-named agent (with a new built-in #tribe xprompt), clan=/family=/tribe= are mutually exclusive and all forbidden alongside %clan — with every emitter, TUI, Rust editor/LSP, docs, and cross-repo reference migrated so nothing breaks.

## Notes

[2026-07-19T22:15:36Z · bryanbugyi34@gmail.com] COMMIT: 2e5445d

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-7o.1](sase-7o.1.md) | Replace the family positional form with family= | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-7o.2](sase-7o.2.md) | Replace %tribe with the tribe= kwarg and add | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-7o.3](sase-7o.3.md) | Update the sase-core editor and LSP grammar | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-7o.4](sase-7o.4.md) | Migrate chezmoi references and regenerate skills | ✓ closed | small | 2026-07-19 | 0 | 0 |
| [sase-7o.5](sase-7o.5.md) | End-to-end exercises of the kwarg grammar | ✓ closed | small | 2026-07-19 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-7o: Fold %tribe and the family form into %id kwargs [closed]"]
    n1["sase-7o.1: Replace the family positional form with family= [closed]"]
    n2["sase-7o.2: Replace %tribe with the tribe= kwarg and add [closed]"]
    n3["sase-7o.3: Update the sase-core editor and LSP grammar [closed]"]
    n4["sase-7o.4: Migrate chezmoi references and regenerate skills [closed]"]
    n5["sase-7o.5: End-to-end exercises of the kwarg grammar [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
    n2 -.-> n3
    n2 -.-> n4
    n2 -.-> n5
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7o.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7o.1/README.md) | [sase-7o.1](sase-7o.1.md) | 1 |
| [bbugyi200.athena.sase-7o.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7o.2/README.md) | [sase-7o.2](sase-7o.2.md) | 1 |
| [bbugyi200.athena.sase-7o.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7o.3/README.md) | [sase-7o.3](sase-7o.3.md) | 1 |
| [bbugyi200.athena.sase-7o.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7o.5/README.md) | [sase-7o.5](sase-7o.5.md) | 1 |
| [bbugyi200.athena.sase-7o.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7o.land/README.md) | [sase-7o](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c8f80b2`](https://github.com/sase-org/sase/commit/c8f80b24a1869bc425810e431a5c0801c69ebb8b) | feat!: require family keyword for name directives (sase-7o.1) | [sase-7o.1](sase-7o.1.md) | 2026-07-19 16:49:07 EDT |
| sase | [`3f41c7c`](https://github.com/sase-org/sase/commit/3f41c7c81a9ae5da291717e3f16994775b6a86ba) | feat!: fold tribe assignment into id kwargs (sase-7o.2) | [sase-7o.2](sase-7o.2.md) | 2026-07-19 17:31:42 EDT |
| sase-core | [`sase-core@889f2f8`](https://github.com/sase-org/sase-core/commit/889f2f83678437aeadc691bc0cb386472fd176b3) | feat(editor)!: move family and tribe grammar onto %id (sase-7o.3) | [sase-7o.3](sase-7o.3.md) | 2026-07-19 17:48:05 EDT |
| sase | [`05cacb0`](https://github.com/sase-org/sase/commit/05cacb0ade7d094c3f7549998b5f1f1327d8e2f8) | fix: preserve concrete family names on retry (sase-7o.5) | [sase-7o.5](sase-7o.5.md) | 2026-07-19 18:06:40 EDT |
| sase--plans | [`sase--plans@2e5445d`](https://github.com/sase-org/sase--plans/commit/2e5445deb47b82c681efe2fc9e1e8ec90330875a) | chore(plans): mark id\_kwargs\_tribe\_family plan done (sase-7o) | [sase-7o](README.md) | 2026-07-19 18:15:36 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2q.cld][1] | Understand why %tribe was folded into %id kwargs, to judge whether a standalone %tab directive fits project direction | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2q.cld/README.md

<!-- sase:referenced-by:end -->
