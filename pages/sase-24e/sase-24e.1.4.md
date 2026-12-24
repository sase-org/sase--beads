# Bead: sase-24e.1.4 — Stop agents from writing the property

[Bead Pages](../README.md) / [sase-24e.1](sase-24e.1.md) / sase-24e.1.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-24e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-24e.plan.md) · **Assignee:** `sase-24e.1.4` · **Size:** small
**Created:** 2026-12-23 21:52:33 EST
**Plan:** [202612/bob\_agent\_instructions.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_agent_instructions.md)

## Description

bob-guard: refuse agent writes that add, change or remove agent_instructions, in the shared write guard and in `bob props update`, which has no agent guard today.

## Dependencies

- **Depends on:** [sase-24e.1.2](sase-24e.1.2.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-24e.1.6](sase-24e.1.6.md) ◐ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-24e.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.4/README.md) | [sase-24e.1.4](sase-24e.1.4.md) | 0 |
