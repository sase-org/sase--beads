# Bead: sase-7s — Agent CLI updates across the SASE CLI and TUI

[Bead Pages](../README.md) / sase-7s

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-19 19:42:44 EDT · **Closed:** 2026-07-19 22:36:25 EDT
**Plan:** [202607/agent\_cli\_updates.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_cli_updates.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/agent_cli_updates.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/agent_cli_updates.md

<!-- sase:links:end -->

## Description

SASE can check and update every installed supported agent CLI (Claude Code, Codex, OpenCode, Qwen Code, Antigravity) through one shared, provider-metadata-driven service layer, exposed as a new `sase agent-cli` command group and as a redesigned Admin Center Updates tab split into Core / Plugins / Agent CLIs sub-tabs with a new `A` keymap.

## Notes

[2026-07-20T02:50:47Z · bryanbugyi34@gmail.com] COMMIT: d3020da

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-7s.1](sase-7s.1.md) | Agent CLI update service layer and provider metadata | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-7s.2](sase-7s.2.md) | sase agent-cli command group | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-7s.3](sase-7s.3.md) | Updates tab split and Agent CLIs sub-tab | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-7s.4](sase-7s.4.md) | End-to-end agent CLI update exercises | ✓ closed | small | 2026-07-19 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-7s: Agent CLI updates across the SASE CLI and TUI [closed]"]
    n1["sase-7s.1: Agent CLI update service layer and provider metadata [closed]"]
    n2["sase-7s.2: sase agent-cli command group [closed]"]
    n3["sase-7s.3: Updates tab split and Agent CLIs sub-tab [closed]"]
    n4["sase-7s.4: End-to-end agent CLI update exercises [closed]"]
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
| [bbugyi200.athena.sase-7s.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7s.1/README.md) | [sase-7s.1](sase-7s.1.md) | 1 |
| [bbugyi200.athena.sase-7s.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7s.2/README.md) | [sase-7s.2](sase-7s.2.md) | 1 |
| [bbugyi200.athena.sase-7s.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7s.3/README.md) | [sase-7s.3](sase-7s.3.md) | 1 |
| [bbugyi200.athena.sase-7s.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7s.land/README.md) | [sase-7s](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`fec5fa6`](https://github.com/sase-org/sase/commit/fec5fa69e2d054ab787e21e4dc52940de319ae04) | feat: add agent CLI update service layer (sase-7s.1) | [sase-7s.1](sase-7s.1.md) | 2026-07-19 20:54:27 EDT |
| sase | [`a3ae3df`](https://github.com/sase-org/sase/commit/a3ae3dfdcdc8c884abf79385c9037198c31301bf) | feat(cli): add agent CLI management commands (sase-7s.2) | [sase-7s.2](sase-7s.2.md) | 2026-07-19 21:18:18 EDT |
| sase | [`1afba63`](https://github.com/sase-org/sase/commit/1afba633d9bfe27bdfbb3fe7598b2d577d51b16f) | feat(tui): add agent CLI update browser (sase-7s.3) | [sase-7s.3](sase-7s.3.md) | 2026-07-19 21:51:22 EDT |
| sase--plans | [`sase--plans@d3020da`](https://github.com/sase-org/sase--plans/commit/d3020da7ee14074d6b82befafbf48d3f61995970) | docs: finalize agent CLI updates epic plan (sase-7s) | [sase-7s](README.md) | 2026-07-19 22:50:46 EDT |
