# Bead: sase-221.1 — AXE typed dispatch fails fast on failed wait\_on predecessors

[Bead Pages](../README.md) / [sase-221](README.md) / sase-221.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7h.plan.md) · **Assignee:** `sase-221.1` · **Size:** medium
**Created:** 2026-12-21 11:57:04 EST
**Plan:** [202612/toobig\_split\_unwedge.md](https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md)

## Description

wait-fail-fast: in the AXE typed-admission dispatcher, skip a structured wait_on dependent as dependency_failed (cascading) when its nearest launched ancestor settled unsuccessfully, keep %wait injection for succeeded predecessors, stop %wait: from splicing into prose after an inline #gh: tag, update the scheduler-jobs docs, and resolve sase-20m.

## Dependencies

- **Blocks:** [sase-221.6](sase-221.6.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-221.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.1/README.md) | [sase-221.1](sase-221.1.md) | 0 |
