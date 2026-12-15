# Bead: sase-h — sase init-skills Command

[Bead Pages](../README.md) / sase-h

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-04-11 20:48:57 EDT · **Closed:** 2026-04-11 21:27:04 EDT
**Plan:** [202604/init\_skills\_1.md](https://github.com/sase-org/sase--plans/blob/main/202604/init_skills_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202604/init_skills_1.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202604/init_skills_1.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-h.1](sase-h.1.md) | XPrompt Model & Parsing (skill + description fields) | ✓ closed | small | 2026-04-11 | 0 | 0 |
| [sase-h.2](sase-h.2.md) | Skill Source Files + sase init-skills Command | ✓ closed | small | 2026-04-11 | 0 | 1 |
| [sase-h.3](sase-h.3.md) | Migration & Cleanup | ✓ closed | small | 2026-04-11 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-h: sase init-skills Command [closed]"]
    n1["sase-h.1: XPrompt Model & Parsing (skill + description fields) [closed]"]
    n2["sase-h.2: Skill Source Files + sase init-skills Command [closed]"]
    n3["sase-h.3: Migration & Cleanup [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`731a7f8`](https://github.com/sase-org/sase/commit/731a7f884c651e5367717c50886a55863b50e00e) | feat(init-skills): Add \`sase init-skills\` command and skill source files (sase-h.2) | [sase-h.2](sase-h.2.md) | 2026-04-11 21:18:00 EDT |
| sase | [`31d4200`](https://github.com/sase-org/sase/commit/31d420065d6a726ab8503535cc0df5de141409f3) | docs: Document generated skill files workflow in AGENTS.md (sase-h.3) | [sase-h.3](sase-h.3.md) | 2026-04-11 21:24:59 EDT |
