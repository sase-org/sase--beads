# Bead: sase-1yx.2.1.4.1.1 — Gate-owned processes are immune to non-gate kills

[Bead Pages](../README.md) / [sase-1yx.2.1.4.1](sase-1yx.2.1.4.1.md) / sase-1yx.2.1.4.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.4.md) · **Assignee:** `sase-1yx.2.1.4.1.1` · **Size:** medium
**Created:** 2026-12-15 20:09:27 EST
**Plan:** [202612/gate\_kill\_guard.md](https://github.com/sase-org/sase--plans/blob/main/202612/gate_kill_guard.md)

## Description

process-guard: gate members stop inheriting the creator's scratch key, decision runs and option commands carry a gate marker instead, and request_user_kill plus terminate_agent_processes never signal a gate-owned process (or anything below it) unless the kill targets that gate; sase agent kill of a gate member never signals the creator.

## Dependencies

- **Blocks:** [sase-1yx.2.1.4.1.3](sase-1yx.2.1.4.1.3.md) ◐ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.4.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.1/README.md) | [sase-1yx.2.1.4.1.1](sase-1yx.2.1.4.1.1.md) | 0 |
