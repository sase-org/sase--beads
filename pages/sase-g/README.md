# Bead: sase-g — Git-Versioned Agent Memory System

[Bead Pages](../README.md) / sase-g

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-04-11 18:49:40 EDT · **Closed:** 2026-04-17 21:32:36 EDT
**Plan:** /home/bryan/projects/github/sase-org/sase/plans/202604/git\_versioned\_memory.md

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-g.1](sase-g.1.md) | Phase 1: Core Storage & CLI | ✓ closed | small | 2026-04-11 | 0 | 1 |
| [sase-g.2](sase-g.2.md) | Phase 2: Prompt Injection | ✓ closed | small | 2026-04-11 | 0 | 1 |
| [sase-g.3](sase-g.3.md) | Phase 3: Bootstrap & Initialization | ✓ closed | small | 2026-04-11 | 0 | 1 |
| [sase-g.4](sase-g.4.md) | Phase 4: Maintenance Operations | ✓ closed | small | 2026-04-11 | 0 | 1 |
| [sase-g.5](sase-g.5.md) | Phase 5: Sync & Sharing | ✓ closed | small | 2026-04-11 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-g: Git-Versioned Agent Memory System [closed]"]
    n1["sase-g.1: Phase 1: Core Storage & CLI [closed]"]
    n2["sase-g.2: Phase 2: Prompt Injection [closed]"]
    n3["sase-g.3: Phase 3: Bootstrap & Initialization [closed]"]
    n4["sase-g.4: Phase 4: Maintenance Operations [closed]"]
    n5["sase-g.5: Phase 5: Sync & Sharing [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`71cb882`](https://github.com/sase-org/sase/commit/71cb882f99e44f24b97802ef423484e11a0fe72c) | feat(memory): add sase memory subcommand with git-versioned storage (sase-g.1) | [sase-g.1](sase-g.1.md) | 2026-04-11 19:03:26 EDT |
| sase | [`98b866b`](https://github.com/sase-org/sase/commit/98b866b05e0053a6da66944ad8e422ab6623387b) | feat(memory): add prompt injection via #memory xprompt and auto-inject config (sase-g.2) | [sase-g.2](sase-g.2.md) | 2026-04-11 19:17:48 EDT |
| sase | [`8fe2fbd`](https://github.com/sase-org/sase/commit/8fe2fbd0deecc79ebdc816b74dc9f3e69063324b) | feat(memory): add bootstrap command to seed initial memory from codebase (sase-g.3) | [sase-g.3](sase-g.3.md) | 2026-04-11 19:35:44 EDT |
| sase | [`da475ec`](https://github.com/sase-org/sase/commit/da475ece6db25e043385888a11a7f0434d282e25) | feat(memory): add reflect and defrag maintenance commands (sase-g.4) | [sase-g.4](sase-g.4.md) | 2026-04-11 19:53:31 EDT |
| sase | [`8faba14`](https://github.com/sase-org/sase/commit/8faba145baa8de3b258029d46ff07584a738c873) | feat(memory): add sync & sharing via git remotes (sase-g.5) | [sase-g.5](sase-g.5.md) | 2026-04-11 20:06:39 EDT |
