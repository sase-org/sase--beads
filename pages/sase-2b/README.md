# Bead: sase-2b — XPrompt LSP Jump To Definition

[Bead Pages](../README.md) / sase-2b

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-07 12:53:03 EDT · **Closed:** 2026-05-07 13:44:03 EDT
**Plan:** [202605/xprompt\_lsp\_jump\_definition.md](https://github.com/sase-org/sase--plans/blob/main/202605/xprompt_lsp_jump_definition.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202605/xprompt_lsp_jump_definition.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202605/xprompt_lsp_jump_definition.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-2b.1](sase-2b.1.md) | Define A Real XPrompt Source Target Contract | ✓ closed | small | 2026-05-07 | 0 | 0 |
| [sase-2b.2](sase-2b.2.md) | Move Definition Resolution Into Core Editor Logic | ✓ closed | small | 2026-05-07 | 0 | 0 |
| [sase-2b.3](sase-2b.3.md) | Wire Standard LSP textDocument/definition | ✓ closed | small | 2026-05-07 | 0 | 0 |
| [sase-2b.4](sase-2b.4.md) | Python Wrapper And End-To-End Helper Coverage | ✓ closed | small | 2026-05-07 | 0 | 1 |
| [sase-2b.5](sase-2b.5.md) | Neovim Smoke Docs And Optional Convenience Mapping | ✓ closed | small | 2026-05-07 | 0 | 0 |
| [sase-2b.6](sase-2b.6.md) | Final Cross-Repo Validation | ✓ closed | small | 2026-05-07 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-2b: XPrompt LSP Jump To Definition [closed]"]
    n1["sase-2b.1: Define A Real XPrompt Source Target Contract [closed]"]
    n2["sase-2b.2: Move Definition Resolution Into Core Editor Logic [closed]"]
    n3["sase-2b.3: Wire Standard LSP textDocument/definition [closed]"]
    n4["sase-2b.4: Python Wrapper And End-To-End Helper Coverage [closed]"]
    n5["sase-2b.5: Neovim Smoke Docs And Optional Convenience Mapping [closed]"]
    n6["sase-2b.6: Final Cross-Repo Validation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`491a286`](https://github.com/sase-org/sase/commit/491a28670a9a29019851bb9d11f7a78a695f36c2) | fix: include xprompt definition paths in helper catalog (sase-2b.4) | [sase-2b.4](sase-2b.4.md) | 2026-05-07 13:32:53 EDT |
