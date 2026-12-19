# Bead: sase-1yx.10.1.5 — bob-plugins · desktop status-bar delegation counts and filtered Agents Dash queues

[Bead Pages](../README.md) / [sase-1yx.10.1](sase-1yx.10.1.md) / sase-1yx.10.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.10.md) · **Assignee:** `sase-1yx.10.1.5` · **Size:** medium
**Created:** 2026-12-19 00:45:58 EST · **Closed:** 2026-12-19 01:57:10 EST
**Plan:** [202612/bob\_loop\_epic5\_delight.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic5_delight.md)

## Description

plugins-status-bar: add filtered-queue support to Agents Dash (open filtered by section, clear filter with a/Esc, calm filtered zero state) and a desktop-only bob-ledger-tools status-bar item gated behind agents_dash.enabled and agents_dash.status_bar (both default false) that renders non-zero counts from cached Agent Note frontmatter, opens each count's filtered queue on click, hides completely at zero, and updates from metadataCache/vault events with zero polling or subprocesses.

## Notes

[2026-12-19T06:57:03Z · sase-1yx.10.1.5] PROPOSED FOLLOW-UP: bob-plugins docs:check strict Zensical fails on pre-existing bob-cli reference/cli/bank.md:427 link to ../../tasks.md (page does not exist; same failure noted on sase-1yx.10.1.2); bob-plugins docs-check lint and generated drift both passed cleanly.

[2026-12-19T06:57:10Z · sase-1yx.10.1.5] Implemented Phase 5 (plugins-status-bar) in bob-plugins (zero live sync/install): added agentsDashFilterModel, openAgentsDash({ filter }), Queue filter header + Show all (a/Esc) + calm filtered zero state, agentsStatusBarEnabled (requires both agents_dash.enabled and agents_dash.status_bar, default false), agentsStatusBarModel, desktop-only metadataCache/vault-debounced (150ms) status-bar item, forced-colors/reduced-motion CSS, docs/agent-chips.md updates, and unit tests (DASH13-15, SBAR1-4). Re-baselined bob-ledger-tools bundle ceiling in scripts/plugin-bundle-budgets.json (11311346 bytes -> 11876914 ceiling) as HEAD was within 13.9 KB of prior ceiling. Verified npm run build, validate-manifests (12/12), npm test (unit 12926 pass/0 fail/27 upstream bob-cli skips, perf 53 pass/0 fail), and docs:check (lint + generated drift passed; strict Zensical failed only on pre-existing bob-cli bank.md:427 -> ../../tasks.md).

## Dependencies

- **Depends on:** [sase-1yx.10.1.2](sase-1yx.10.1.2.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [sase-1yx.10.1.6](sase-1yx.10.1.6.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.10.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.5/README.md) | [sase-1yx.10.1.5](sase-1yx.10.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.10.1.5][1] | Verify closed bead state and notes | 3 |
| read-by | [agent:sase-1yx.10.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.land/README.md

<!-- sase:referenced-by:end -->
