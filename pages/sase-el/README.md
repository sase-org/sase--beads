# Bead: sase-el — Durable agent-CLI update history in the Admin Center Agent CLIs sub-tab

[Bead Pages](../README.md) / sase-el

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sk](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sk/README.md) · **Assignee:** `sase-el.land`
**Created:** 2026-08-03 06:52:57 EDT · **Closed:** 2026-08-03 11:03:39 EDT
**Plan:** [202608/agent\_cli\_update\_history.md](https://github.com/sase-org/sase--plans/blob/main/202608/agent_cli_update_history.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/agent_cli_update_history.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/agent_cli_update_history.md

<!-- sase:links:end -->

## Description

Every sase-managed agent-CLI update run is recorded to a durable, bounded journal, and the Agent CLIs sub-tab renders that history beneath the selected CLI's detail panel — per-CLI by default, with a toggle to a run-grouped timeline across all CLIs — without any disk I/O on the keystroke path.

## Notes

[2026-08-03T15:03:39Z · sase-el.land] Land audit complete for Agent CLI update history. Reviewed phases, commits, and source areas: 55eb24331 journal in src/sase/agent_clis/history.py plus execute_agent_cli_updates trigger paths; e4ad93916 load/config/session plumbing in plugins_browser_loading.py, plugins_browser_pane.py, plugins_browser_agent_clis.py, default_config, schema, and session state; a086b0f30 render/scope toggle in plugins_browser_agent_clis_history.py and Agent CLIs pane actions; d55db39c9 docs/help/visual goldens; post-start commits 2c70516, c449ce2, and f0e562b establishing the sase.core.time configured-timezone display contract. Integration done: the absolute branch of Agent CLI history _relative_time uses format_local(epoch, "%b %d %H:%M"); the boundary test now runs under tz_divergence and asserts the literal configured-timezone wall time Jan 07 03:00; source scan found no remaining bare display conversion in the epic source paths, with journal creation continuing to use datetime.now(get_timezone()) as allowed. Verification: just install passed; focused pytest for tests/agent_clis plus Agent CLIs pane/history tests passed 81/81; just test-visual -k agent_clis_history passed 3 passed and 1 skipped; targeted marked/update-preview visual rerun passed 2 passed and 1 skipped after aligning the visual helper default with the production history-enabled config. Full gate: the first just check exposed two deterministic stale-helper visual failures and two @-prefix/xprompt suite-load failures; exact prompt-bar nodeids passed immediately in isolation. After the helper fix, the second just check passed fmt, lint, symvision, toobig, SASE validation, and committed-plans checks, and pytest failed only the known sase-e2 lock-timeout flake after 25,825 passed, 7 skipped, and 69 warnings in 223.98s; the exact lock node had passed immediately in isolation earlier in this land run. Follow-up accounting: phase proposals from sase-el.1, sase-el.2, and sase-el.3 for the lock timeout were consolidated into existing in-progress task sase-e2 because they share the same full-suite-only bead mutation deadline defect and isolated-pass signature. The separate sase-el.3 @-prefix directory drilldown proposal corroborated existing task sase-ea, promoting it from canceled to ready. No proposal was silently declined and no duplicate task was created. Closing done without force.

[2026-08-03T15:07:05Z · sase-el.land] Finalizer verification: focused history tests passed, visual subsets passed, committed-plan validation passed, post-close Symvision passed, and full just check was blocked only by the existing sase-e2 contention flake that passed in isolation.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-el.1](sase-el.1.md) | Durable agent-CLI update run journal | ✓ closed | medium | 2026-08-03 | 1 | 1 |
| [sase-el.2](sase-el.2.md) | Pane load path, config, and session state | ✓ closed | small | 2026-08-03 | 1 | 1 |
| [sase-el.3](sase-el.3.md) | History panel rendering and scope toggle | ✓ closed | medium | 2026-08-03 | 1 | 1 |
| [sase-el.4](sase-el.4.md) | Help, docs, and visual goldens | ✓ closed | small | 2026-08-03 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-el: Durable agent-CLI update history in the Admin Center Agent CLIs sub-tab [closed]"]
    n1["sase-el.1: Durable agent-CLI update run journal [closed]"]
    n2["sase-el.2: Pane load path, config, and session state [closed]"]
    n3["sase-el.3: History panel rendering and scope toggle [closed]"]
    n4["sase-el.4: Help, docs, and visual goldens [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-el.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-el.1/README.md) | [sase-el.1](sase-el.1.md) | 1 |
| [bbugyi200.athena.sase-el.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-el.2/README.md) | [sase-el.2](sase-el.2.md) | 1 |
| [bbugyi200.athena.sase-el.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-el.3/README.md) | [sase-el.3](sase-el.3.md) | 1 |
| [bbugyi200.athena.sase-el.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-el.4/README.md) | [sase-el.4](sase-el.4.md) | 1 |
| [bbugyi200.athena.sase-el.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-el.land.md) | [sase-el](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`55eb243`](https://github.com/sase-org/sase/commit/55eb24331e77f758be540d45c9db4451cac84b5e) | feat(agent-clis): journal update runs | [sase-el.1](sase-el.1.md) | 2026-08-03 07:24:35 EDT |
| sase | [`e4ad939`](https://github.com/sase-org/sase/commit/e4ad939168acf54a963c5a404a39cbd059ef969e) | feat(agent-clis): wire update history into pane load, config, and session state | [sase-el.2](sase-el.2.md) | 2026-08-03 08:06:12 EDT |
| sase | [`a086b0f`](https://github.com/sase-org/sase/commit/a086b0f30ecef9cf0f66891695650fd165fd8f5d) | feat(agent-clis): render update history panel | [sase-el.3](sase-el.3.md) | 2026-08-03 08:43:52 EDT |
| sase | [`d55db39`](https://github.com/sase-org/sase/commit/d55db39c9fb6c0b1e63d7bd838d62bb1f4df6785) | feat(ace): polish agent CLI update history | [sase-el.4](sase-el.4.md) | 2026-08-03 10:29:16 EDT |
| sase | [`cd9815f`](https://github.com/sase-org/sase/commit/cd9815ff60ca70840e1530c82394ebf8c2d4e175) | test: harden agent CLI history timezone checks | [sase-el](README.md) | 2026-08-03 11:08:15 EDT |
| sase--plans | [`sase--plans@3d74ad6`](https://github.com/sase-org/sase--plans/commit/3d74ad66b4133305a4a30896ce1452a1be70164a) | docs: mark agent CLI update history plan done | [sase-el](README.md) | 2026-08-03 11:08:46 EDT |
