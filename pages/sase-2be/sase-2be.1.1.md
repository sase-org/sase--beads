# Bead: sase-2be.1.1 — Make Telegram launches independent of the repeat helper

[Bead Pages](../README.md) / [sase-2be.1](sase-2be.1.md) / sase-2be.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2be--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2be.md) · **Assignee:** `sase-2be.1.1` · **Size:** small
**Created:** 2027-01-01 21:05:54 EST · **Closed:** 2027-01-02 02:50:38 EST
**Plan:** [202701/delete\_unused\_features.md](https://github.com/sase-org/sase--plans/blob/main/202701/delete_unused_features.md)

## Description

telegram: free sase-telegram from repeat_launcher before its removal.

## Notes

[2027-01-02T07:50:07Z · sase-2be.1.1--1] DELETION LEDGER: repeat (telegram prep), removed
scope: sase-telegram, starting SHA cfb9d3bbfbb9c98f4f01945521ace95e19f5a0a5, paths: src/sase_telegram/inbound_handlers/agent_launch.py, tests/test_inbound.py, tests/test_launch_model_label.py (include this commit under repeat in the report)
gone: Telegram launch notifications no longer import sase.agent.repeat_launcher or render _repeat×N_ fallback titles / repeat-count model fallbacks
instead: use %{a | b | c} fan-out prompts for multi-agent launches from Telegram
why: decouple sase-telegram from sase.agent.repeat_launcher before removing %repeat in sase-2be.1.2 (per plan:202701/delete_unused_features.md Phase telegram)
kept: launch_agents_from_cwd, plan_prompt_fanout_variants, extract_prompt_directives, multi_prompt segment validation, and per-slot model notification resolution for ordinary, multi-segment, and %{...} fan-out Telegram launches

[2027-01-02T07:50:38Z · sase-2be.1.1--1] Decoupled sase-telegram agent launches from sase.agent.repeat_launcher, added regression tests for ordinary launches without repeat_launcher, per-model fan-out notifications, multi-segment prompts, and directive parse errors; verified sase tool run check in sase-telegram (run d48bf103cd177bea04201e1fabba9143, monitor xgt6g7088a80) passed exit 0 (ruff format/check, mypy, 1446 pytest passed); verified no --epic-symbol entries remain.

## Dependencies

- **Blocks:** [sase-2be.1.2](sase-2be.1.2.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-2be.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2be.1.1.md) | [sase-2be.1.1](sase-2be.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-telegram | [`sase-telegram@bd25df7`](https://github.com/sase-org/sase-telegram/commit/bd25df7687bcd959d4cff650e2daad4b24881921) | refactor(launch): decouple Telegram launches from repeat\_launcher | [sase-2be.1.1](sase-2be.1.1.md) | 2027-01-02 02:51:32 EST |
