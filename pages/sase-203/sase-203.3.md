# Bead: sase-203.3 — Ratchet sase-core pin and add usage history config, shared loader, and envelope

[Bead Pages](../README.md) / [sase-203](README.md) / sase-203.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.76.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.76.plan.md) · **Assignee:** `sase-203.3` · **Size:** medium
**Created:** 2026-12-18 08:42:24 EST
**Plan:** [202612/usage\_stats\_view.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_stats_view.md)

## Description

usage-config-loader: Ratchet sase-core-revision.txt and update tools/validate_sase_core_rs, add llm_provider.usage_metrics.history_days to config and sase.schema.json, wire Python usage/stats facades, build the Textual-free src/sase/stats/usage/ loader and usage_stats_envelope, add Usage grouping/legend constants to stats/registry.py, branch view == "usage" early in stats/loader.py, and add unit tests.

## Dependencies

- **Depends on:** [sase-203.2](sase-203.2.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [sase-203.4](sase-203.4.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-203.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.3/README.md) | [sase-203.3](sase-203.3.md) | 0 |
