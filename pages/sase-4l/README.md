# Bead: sase-4l — Fill in Missing Vim Keymaps in the Prompt Input Widget

[Bead Pages](../README.md) / sase-4l

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-06-12 12:50:02 EDT · **Closed:** 2026-06-12 14:17:09 EDT
**Plan:** [202606/prompt\_vim\_keymaps.md](https://github.com/sase-org/sase--plans/blob/main/202606/prompt_vim_keymaps.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202606/prompt_vim_keymaps.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202606/prompt_vim_keymaps.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-4l.1](sase-4l.1.md) | Phase 1 — Vim register, yank operator, and paste (\`y\`, \`yy\`, \`Y\`, \`p\`, \`P\`) | ✓ closed | small | 2026-06-12 | 1 | 1 |
| [sase-4l.2](sase-4l.2.md) | Phase 2 — Visual mode (\`v\`, \`V\`) — depends on Phase 1 | ✓ closed | small | 2026-06-12 | 1 | 1 |
| [sase-4l.3](sase-4l.3.md) | Phase 3 — Quote/bracket text objects and \`%\` motion — depends on Phase 2 | ✓ closed | small | 2026-06-12 | 1 | 1 |
| [sase-4l.4](sase-4l.4.md) | Phase 4 — Fidelity fixes and small commands (\`cw\`, \`r\`, redo, \`X\`, \`S\`, \`ge\`, \`gE\`) — independent | ✓ closed | small | 2026-06-12 | 1 | 1 |
| [sase-4l.5](sase-4l.5.md) | Phase 5 — Paragraph motions and text objects (\`{\`, \`}\`, \`ip\`, \`ap\`) — visual wiring depends on Phase 2 | ✓ closed | small | 2026-06-12 | 1 | 1 |
| [sase-4l.6](sase-4l.6.md) | Phase 6 — Indent and case operators (\`\>\>\`, \`\<\<\`, visual \`\>\`/\`\<\`, \`gu\`, \`gU\`, \`g~\`) — depends on Phases 1–2 | ✓ closed | small | 2026-06-12 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-4l: Fill in Missing Vim Keymaps in the Prompt Input Widget [closed]"]
    n1["sase-4l.1: Phase 1 — Vim register, yank operator, and paste (`y`, `yy`, `Y`, `p`, `P`) [closed]"]
    n2["sase-4l.2: Phase 2 — Visual mode (`v`, `V`) — depends on Phase 1 [closed]"]
    n3["sase-4l.3: Phase 3 — Quote/bracket text objects and `%` motion — depends on Phase 2 [closed]"]
    n4["sase-4l.4: Phase 4 — Fidelity fixes and small commands (`cw`, `r`, redo, `X`, `S`, `ge`, `gE`) — independent [closed]"]
    n5["sase-4l.5: Phase 5 — Paragraph motions and text objects (`{`, `}`, `ip`, `ap`) — visual wiring depends on Phase 2 [closed]"]
    n6["sase-4l.6: Phase 6 — Indent and case operators (`&gt;&gt;`, `&lt;&lt;`, visual `&gt;`/`&lt;`, `gu`, `gU`, `g~`) — depends on Phases 1–2 [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n1 -.-> n6
    n2 -.-> n3
    n2 -.-> n5
    n2 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-4l.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-4l.1/README.md) | [sase-4l.1](sase-4l.1.md) | 1 |
| [bbugyi200.athena.sase-4l.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-4l.2/README.md) | [sase-4l.2](sase-4l.2.md) | 1 |
| [bbugyi200.athena.sase-4l.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-4l.3/README.md) | [sase-4l.3](sase-4l.3.md) | 1 |
| [bbugyi200.athena.sase-4l.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-4l.4/README.md) | [sase-4l.4](sase-4l.4.md) | 1 |
| [bbugyi200.athena.sase-4l.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-4l.5/README.md) | [sase-4l.5](sase-4l.5.md) | 1 |
| [bbugyi200.athena.sase-4l.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-4l.6/README.md) | [sase-4l.6](sase-4l.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a8603da`](https://github.com/sase-org/sase/commit/a8603da30bd21ab891a669aed1730268530f8087) | feat: add prompt Vim yank and paste (sase-4l.1) | [sase-4l.1](sase-4l.1.md) | 2026-06-12 13:19:00 EDT |
| sase | [`915fdc7`](https://github.com/sase-org/sase/commit/915fdc737dda451657b2775dce14dec0bd17d546) | feat(ace): add vim prompt fidelity commands (sase-4l.4) | [sase-4l.4](sase-4l.4.md) | 2026-06-12 13:25:36 EDT |
| sase | [`ef4363f`](https://github.com/sase-org/sase/commit/ef4363fdccea2aa38f372a2ada328b35e9c45129) | feat(ace): add prompt Vim visual mode (sase-4l.2) | [sase-4l.2](sase-4l.2.md) | 2026-06-12 13:43:38 EDT |
| sase | [`abb8f9e`](https://github.com/sase-org/sase/commit/abb8f9ecd38aef6c6e15385165e903f343e499b4) | feat: add vim paragraph motions to prompt input (sase-4l.5) | [sase-4l.5](sase-4l.5.md) | 2026-06-12 13:58:26 EDT |
| sase | [`14c0021`](https://github.com/sase-org/sase/commit/14c00218029a4a7736b264e7fecb874e242b5021) | feat(ace): add prompt vim quote and bracket text objects (sase-4l.3) | [sase-4l.3](sase-4l.3.md) | 2026-06-12 14:02:37 EDT |
| sase | [`db9214c`](https://github.com/sase-org/sase/commit/db9214c5f2201ad889d95ac4ea84a4f988aeb258) | feat: add prompt vim indent and case operators (sase-4l.6) | [sase-4l.6](sase-4l.6.md) | 2026-06-12 14:08:40 EDT |
