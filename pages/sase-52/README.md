# Bead: sase-52 — alt\_brace\_syntax: migrate alt shorthand from %(...) to %{...}

[Bead Pages](../README.md) / sase-52

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-06-20 14:27:13 EDT · **Closed:** 2026-06-20 17:07:11 EDT
**Plan:** [202606/alt\_brace\_syntax.md](https://github.com/sase-org/sase--plans/blob/main/202606/alt_brace_syntax.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202606/alt_brace_syntax.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202606/alt_brace_syntax.md

<!-- sase:links:end -->

## Notes

[2026-06-20T21:07:55Z · bryanbugyi34@gmail.com] COMMIT: 631e31d96

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-52.1](sase-52.1.md) | Phase 1: Core Grammar Contract | ✓ closed | small | 2026-06-20 | 1 | 1 |
| [sase-52.2](sase-52.2.md) | Phase 2: Python Fan-Out Integration | ✓ closed | small | 2026-06-20 | 1 | 1 |
| [sase-52.3](sase-52.3.md) | Phase 3: ACE Prompt Editing Behavior | ✓ closed | small | 2026-06-20 | 1 | 1 |
| [sase-52.4](sase-52.4.md) | Phase 4: ACE Prompt Syntax Highlighting | ✓ closed | small | 2026-06-20 | 1 | 1 |
| [sase-52.5](sase-52.5.md) | Phase 5: LSP And Neovim Highlighting | ✓ closed | small | 2026-06-20 | 1 | 1 |
| [sase-52.6](sase-52.6.md) | Phase 6: Neovim Editing Behavior | ✓ closed | small | 2026-06-20 | 0 | 0 |
| [sase-52.7](sase-52.7.md) | Phase 7: Documentation, Cleanup, And Cross-Repo Verification | ✓ closed | small | 2026-06-20 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-52: alt_brace_syntax: migrate alt shorthand from %(...) to %{...} [closed]"]
    n1["sase-52.1: Phase 1: Core Grammar Contract [closed]"]
    n2["sase-52.2: Phase 2: Python Fan-Out Integration [closed]"]
    n3["sase-52.3: Phase 3: ACE Prompt Editing Behavior [closed]"]
    n4["sase-52.4: Phase 4: ACE Prompt Syntax Highlighting [closed]"]
    n5["sase-52.5: Phase 5: LSP And Neovim Highlighting [closed]"]
    n6["sase-52.6: Phase 6: Neovim Editing Behavior [closed]"]
    n7["sase-52.7: Phase 7: Documentation, Cleanup, And Cross-Repo Verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
    n1 -.-> n7
    n2 -.-> n7
    n3 -.-> n7
    n4 -.-> n7
    n5 -.-> n6
    n5 -.-> n7
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-52](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-52/README.md) | [sase-52](README.md) | 1 |
| [bbugyi200.athena.sase-52.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-52.1/README.md) | [sase-52.1](sase-52.1.md) | 1 |
| [bbugyi200.athena.sase-52.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-52.2/README.md) | [sase-52.2](sase-52.2.md) | 1 |
| [bbugyi200.athena.sase-52.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-52.3/README.md) | [sase-52.3](sase-52.3.md) | 1 |
| [bbugyi200.athena.sase-52.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-52.4/README.md) | [sase-52.4](sase-52.4.md) | 1 |
| [bbugyi200.athena.sase-52.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-52.5/README.md) | [sase-52.5](sase-52.5.md) | 1 |
| [bbugyi200.athena.sase-52.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-52.7/README.md) | [sase-52.7](sase-52.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@f47e7cc`](https://github.com/sase-org/sase-core/commit/f47e7cc2964260df52f5b0934663b5b1f056c6b9) | feat(agent\_launch): support %{...} alt fan-out shorthand (sase-52.1) | [sase-52.1](sase-52.1.md) | 2026-06-20 15:09:50 EDT |
| sase | [`2cb2239`](https://github.com/sase-org/sase/commit/2cb2239e4018902d9b4c5ba2921f011ccec2c371) | feat(xprompt): wire %{...} brace alt shorthand through Python fan-out (sase-52.2) | [sase-52.2](sase-52.2.md) | 2026-06-20 15:24:01 EDT |
| sase | [`57e9fd6`](https://github.com/sase-org/sase/commit/57e9fd6f35f9ef2f197d65ffe97a6dd422b426df) | feat(tui): highlight %{...} alt shorthand in ACE prompt input (sase-52.4) | [sase-52.4](sase-52.4.md) | 2026-06-20 15:37:49 EDT |
| sase | [`2e5d157`](https://github.com/sase-org/sase/commit/2e5d1578bc4b4b154507414687354c059784c477) | feat(ace): add %{...} alt-shorthand prompt editing behavior (sase-52.3) | [sase-52.3](sase-52.3.md) | 2026-06-20 15:48:18 EDT |
| sase-core | [`sase-core@0d4f6ec`](https://github.com/sase-org/sase-core/commit/0d4f6ec29645406222e82eef304c53c5b57e83a9) | feat(lsp): advertise %{A \| B} alt shorthand in directive surfaces (sase-52.5) | [sase-52.5](sase-52.5.md) | 2026-06-20 16:00:56 EDT |
| sase | [`f338e8a`](https://github.com/sase-org/sase/commit/f338e8a5eb51eb209e87a03334afdcf17214cd43) | docs(xprompt): document %{} alt brace shorthand (sase-52.7) | [sase-52.7](sase-52.7.md) | 2026-06-20 17:01:30 EDT |
| sase | [`47237dc`](https://github.com/sase-org/sase/commit/47237dcc1874e8849ae12a857f9f6d073a119bc8) | chore: Add SDD prompt and plan for complete\_sase\_52\_alt\_directive\_predicate (sase-52) | [sase-52](README.md) | 2026-06-20 17:08:11 EDT |
