# Bead: sase-55 — Reasoning-Effort Levels for XPrompt Model/Provider Selection

[Bead Pages](../README.md) / sase-55

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-06-23 11:22:11 EDT · **Closed:** 2026-06-23 14:33:28 EDT
**Plan:** [202606/xprompt\_effort\_levels.md](https://github.com/sase-org/sase--plans/blob/main/202606/xprompt_effort_levels.md)

## Previously Closed

> ↺ Closed 2026-06-23T18:17:07Z · (unrecorded)
>
> Verified all child work and associated commits are complete
>
> Reopened 2026-06-23T18:20:10Z by a status update

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202606/xprompt_effort_levels.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202606/xprompt_effort_levels.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-55.1](sase-55.1.md) | Phase 1 — Effort vocabulary + directive parsing (xprompt layer) | ✓ closed | small | 2026-06-23 | 1 | 1 |
| [sase-55.2](sase-55.2.md) | Phase 2 — \`default\_effort\` config field | ✓ closed | small | 2026-06-23 | 1 | 1 |
| [sase-55.3](sase-55.3.md) | Phase 3 — Invocation threading + provider translation | ✓ closed | small | 2026-06-23 | 1 | 1 |
| [sase-55.4](sase-55.4.md) | Phase 4 — Metadata persistence + uniform TUI display | ✓ closed | small | 2026-06-23 | 1 | 2 |
| [sase-55.5](sase-55.5.md) | Phase 5 — Rust core parity + editor completion | ✓ closed | small | 2026-06-23 | 1 | 2 |
| [sase-55.6](sase-55.6.md) | Phase 6 — chezmoi migration + docs | ✓ closed | small | 2026-06-23 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-55: Reasoning-Effort Levels for XPrompt Model/Provider Selection [closed]"]
    n1["sase-55.1: Phase 1 — Effort vocabulary + directive parsing (xprompt layer) [closed]"]
    n2["sase-55.2: Phase 2 — `default_effort` config field [closed]"]
    n3["sase-55.3: Phase 3 — Invocation threading + provider translation [closed]"]
    n4["sase-55.4: Phase 4 — Metadata persistence + uniform TUI display [closed]"]
    n5["sase-55.5: Phase 5 — Rust core parity + editor completion [closed]"]
    n6["sase-55.6: Phase 6 — chezmoi migration + docs [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
    n2 -.-> n3
    n2 -.-> n4
    n2 -.-> n6
    n3 -.-> n4
    n3 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-55.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-55.1/README.md) | [sase-55.1](sase-55.1.md) | 1 |
| [bbugyi200.athena.sase-55.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-55.2/README.md) | [sase-55.2](sase-55.2.md) | 1 |
| [bbugyi200.athena.sase-55.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-55.3/README.md) | [sase-55.3](sase-55.3.md) | 1 |
| [bbugyi200.athena.sase-55.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-55.4/README.md) | [sase-55.4](sase-55.4.md) | 2 |
| [bbugyi200.athena.sase-55.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-55.5/README.md) | [sase-55.5](sase-55.5.md) | 2 |
| [bbugyi200.athena.sase-55.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-55.6/README.md) | [sase-55.6](sase-55.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9b5a715`](https://github.com/sase-org/sase/commit/9b5a715f21995ffdd6b455aaa6e59756a5eafb0c) | feat(xprompt): parse reasoning-effort levels in directives (sase-55.1) | [sase-55.1](sase-55.1.md) | 2026-06-23 12:23:00 EDT |
| sase | [`88bc7f1`](https://github.com/sase-org/sase/commit/88bc7f1266df53f98078c5322b7895491ba0a67c) | feat(llm\_provider): add default\_effort config field (sase-55.2) | [sase-55.2](sase-55.2.md) | 2026-06-23 12:39:14 EDT |
| sase | [`b979c54`](https://github.com/sase-org/sase/commit/b979c54bb12ae328b845f1605fc7d9d865a6f945) | test(core): cover model@effort suffix stripping in agent-launch fanout (sase-55.5) | [sase-55.5](sase-55.5.md) | 2026-06-23 13:03:18 EDT |
| sase-core | [`sase-core@afdaaac`](https://github.com/sase-org/sase-core/commit/afdaaac1798a404dc0cf44b2eca262f5e1ab933c) | feat(editor): mirror reasoning-effort vocabulary in directive grammar (sase-55.5) | [sase-55.5](sase-55.5.md) | 2026-06-23 13:04:07 EDT |
| sase | [`7535d98`](https://github.com/sase-org/sase/commit/7535d98b718faaa5489e7ea7bc447e210b3edff1) | feat(llm\_provider): translate reasoning effort into per-run CLI args (sase-55.3) | [sase-55.3](sase-55.3.md) | 2026-06-23 13:10:21 EDT |
| sase | [`85ebbe6`](https://github.com/sase-org/sase/commit/85ebbe6733b647ff6de0c65932cfae4111d523ef) | docs: document reasoning-effort directive and default\_effort config (sase-55.6) | [sase-55.6](sase-55.6.md) | 2026-06-23 13:23:14 EDT |
| sase | [`d6b9ebe`](https://github.com/sase-org/sase/commit/d6b9ebe1bf1e3f7bdc742783a8eb281feb7136bd) | feat(ace): persist and display reasoning effort uniformly (sase-55.4) | [sase-55.4](sase-55.4.md) | 2026-06-23 13:53:41 EDT |
| sase-core | [`sase-core@348b73b`](https://github.com/sase-org/sase-core/commit/348b73b822e96753c2afae344dd1c90e17b3a6f4) | feat(agent-scan): project reasoning\_effort through the scan wire (sase-55.4) | [sase-55.4](sase-55.4.md) | 2026-06-23 14:04:22 EDT |
