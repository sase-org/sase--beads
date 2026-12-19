# Bead: sase-1yx.10.1.5 — bob-plugins · desktop status-bar delegation counts and filtered Agents Dash queues

[Bead Pages](../README.md) / [sase-1yx.10.1](sase-1yx.10.1.md) / sase-1yx.10.1.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.10.md) · **Assignee:** `sase-1yx.10.1.5` · **Size:** medium
**Created:** 2026-12-19 00:45:58 EST
**Plan:** [202612/bob\_loop\_epic5\_delight.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic5_delight.md)

## Description

plugins-status-bar: add filtered-queue support to Agents Dash (open filtered by section, clear filter with a/Esc, calm filtered zero state) and a desktop-only bob-ledger-tools status-bar item gated behind agents_dash.enabled and agents_dash.status_bar (both default false) that renders non-zero counts from cached Agent Note frontmatter, opens each count's filtered queue on click, hides completely at zero, and updates from metadataCache/vault events with zero polling or subprocesses.

## Dependencies

- **Depends on:** [sase-1yx.10.1.2](sase-1yx.10.1.2.md) ◐ · ⧖ 2026-12-19
- **Blocks:** [sase-1yx.10.1.6](sase-1yx.10.1.6.md) ◐ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.10.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.5/README.md) | [sase-1yx.10.1.5](sase-1yx.10.1.5.md) | 0 |
