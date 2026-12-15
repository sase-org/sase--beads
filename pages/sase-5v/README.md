# Bead: sase-5v — Factor pyvendor + bugyi.sh into basher and migrate sase + chezmoi

[Bead Pages](../README.md) / sase-5v

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-12 19:20:31 EDT · **Closed:** 2026-07-13 07:13:15 EDT
**Plan:** [202607/basher\_extraction.md](https://github.com/sase-org/sase--plans/blob/main/202607/basher_extraction.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/basher_extraction.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/basher_extraction.md

<!-- sase:links:end -->

## Notes

[2026-07-13T11:17:09Z · bryanbugyi34@gmail.com] COMMIT: 1de2d42

[2026-07-30T21:49:06Z · bryanbugyi34@gmail.com] [2026-07-13T11:16:05Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 4144a61a4

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-5v.1](sase-5v.1.md) | Initialize the repo; port the engine and core commands | ✓ closed | small | 2026-07-12 | 0 | 0 |
| [sase-5v.2](sase-5v.2.md) | Config layers, status/update, and UX polish | ✓ closed | small | 2026-07-12 | 0 | 0 |
| [sase-5v.3](sase-5v.3.md) | Full test suite + coverage gate | ✓ closed | small | 2026-07-12 | 0 | 0 |
| [sase-5v.4](sase-5v.4.md) | CI, release automation, README | ✓ closed | small | 2026-07-12 | 0 | 0 |
| [sase-5v.5](sase-5v.5.md) | First release: v0.2.0 on PyPI | ✓ closed | small | 2026-07-12 | 1 | 0 |
| [sase-5v.6](sase-5v.6.md) | Migrate sase to the published package | ✓ closed | small | 2026-07-12 | 1 | 1 |
| [sase-5v.7](sase-5v.7.md) | Migrate chezmoi and retire the scripts | ✓ closed | small | 2026-07-12 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-5v: Factor pyvendor + bugyi.sh into basher and migrate sase + chezmoi [closed]"]
    n1["sase-5v.1: Initialize the repo; port the engine and core commands [closed]"]
    n2["sase-5v.2: Config layers, status/update, and UX polish [closed]"]
    n3["sase-5v.3: Full test suite + coverage gate [closed]"]
    n4["sase-5v.4: CI, release automation, README [closed]"]
    n5["sase-5v.5: First release: v0.2.0 on PyPI [closed]"]
    n6["sase-5v.6: Migrate sase to the published package [closed]"]
    n7["sase-5v.7: Migrate chezmoi and retire the scripts [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-5v](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-5v.md) | [sase-5v](README.md) | 2 |
| [bbugyi200.athena.sase-5v.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-5v.5.md) | [sase-5v.5](sase-5v.5.md) | 0 |
| [bbugyi200.athena.sase-5v.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5v.6/README.md) | [sase-5v.6](sase-5v.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d643af6`](https://github.com/sase-org/sase/commit/d643af684dd90f11099195b33b27200d4eb91df8) | chore: remove unused vendored bugyi shell library (sase-5v.6) | [sase-5v.6](sase-5v.6.md) | 2026-07-13 06:51:24 EDT |
| sase | [`d6b6ab7`](https://github.com/sase-org/sase/commit/d6b6ab73f53bb19b6f4f46b4bf275a1abacab753) | docs: document basher vendoring workflow (sase-5v) | [sase-5v](README.md) | 2026-07-13 07:16:11 EDT |
| sase--plans | [`sase--plans@6cd1551`](https://github.com/sase-org/sase--plans/commit/6cd1551c990c985494d85abd3cad8e28db1ed48a) | docs: mark basher extraction plan done (sase-5v) | [sase-5v](README.md) | 2026-07-13 07:17:27 EDT |
