# Bead: sase-6b — Placeholder completion in the prompt input and editors (LSP)

[Bead Pages](../README.md) / sase-6b

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-16 08:49:16 EDT · **Closed:** 2026-07-16 10:05:00 EDT
**Plan:** [202607/placeholder\_completion.md](https://github.com/sase-org/sase--plans/blob/main/202607/placeholder_completion.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/placeholder_completion.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/placeholder_completion.md

<!-- sase:links:end -->

## Description

Typing inside <> brackets in the ACE prompt input or in any LSP-attached editor (e.g. Neovim via sase-nvim) offers completion of placeholder texts already used elsewhere in the current prompt, including immediately after snippet expansions like cbi that park the cursor inside brackets. Placeholders are also highlighted so reused terms read consistently and beautifully.

## Notes

[2026-07-16T14:17:48Z · bryanbugyi34@gmail.com] COMMIT: f52122b

[2026-07-30T21:57:18Z · bryanbugyi34@gmail.com] [2026-07-16T14:16:56Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 9292e5bf3

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-6b.1](sase-6b.1.md) | Placeholder engine and LSP completion source in sase-core | ✓ closed | small | 2026-07-16 | 1 | 1 |
| [sase-6b.2](sase-6b.2.md) | ACE prompt input placeholder completion, snippet triggering, and highlighting | ✓ closed | small | 2026-07-16 | 1 | 1 |
| [sase-6b.3](sase-6b.3.md) | sase-nvim placeholder completion smoke coverage and docs | ✓ closed | small | 2026-07-16 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-6b: Placeholder completion in the prompt input and editors (LSP) [closed]"]
    n1["sase-6b.1: Placeholder engine and LSP completion source in sase-core [closed]"]
    n2["sase-6b.2: ACE prompt input placeholder completion, snippet triggering, and highlighting [closed]"]
    n3["sase-6b.3: sase-nvim placeholder completion smoke coverage and docs [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6b](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-6b.md) | [sase-6b](README.md) | 2 |
| [bbugyi200.athena.sase-6b.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6b.1/README.md) | [sase-6b.1](sase-6b.1.md) | 1 |
| [bbugyi200.athena.sase-6b.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6b.2/README.md) | [sase-6b.2](sase-6b.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@b90ffdc`](https://github.com/sase-org/sase-core/commit/b90ffdc479287215a18ae1aac50e0dfe2f6e5772) | feat(editor): add placeholder completion support (sase-6b.1) | [sase-6b.1](sase-6b.1.md) | 2026-07-16 09:07:54 EDT |
| sase | [`b74adbf`](https://github.com/sase-org/sase/commit/b74adbf4cad66da4435017a41df074965d53a694) | feat(tui): add prompt placeholder completion (sase-6b.2) | [sase-6b.2](sase-6b.2.md) | 2026-07-16 09:35:57 EDT |
| sase | [`9292e5b`](https://github.com/sase-org/sase/commit/9292e5bf38eb93e9b7d2ae80316400d04bf52bae) | build(deps): require sase-core-rs 0.5.0 (sase-6b) | [sase-6b](README.md) | 2026-07-16 10:16:56 EDT |
| sase--plans | [`sase--plans@f52122b`](https://github.com/sase-org/sase--plans/commit/f52122babcb505bb469f0a145fcb492e78f430c6) | docs: mark placeholder completion plan done (sase-6b) | [sase-6b](README.md) | 2026-07-16 10:17:48 EDT |
