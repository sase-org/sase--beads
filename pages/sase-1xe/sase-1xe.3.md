# Bead: sase-1xe.3 — Same-plan waits resolve when the producer settles (sase-11k)

[Bead Pages](../README.md) / [sase-1xe](README.md) / sase-1xe.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6j.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6j.plan.md) · **Assignee:** `sase-1xe.3` · **Size:** medium
**Created:** 2026-12-12 10:09:02 EST
**Plan:** [202612/ready\_bug\_beads\_sequential\_fix.md](https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md)

## Description

wait_settlement: make logical same-plan waits on proc and agent units resolve at terminal settlement instead of launch, in sase-core plus the Python wait resolver, without hanging older callers (sase-11k).

## Dependencies

- **Depends on:** [sase-1xe.2](sase-1xe.2.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [sase-1xe.4](sase-1xe.4.md) ◐ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xe.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.3/README.md) | [sase-1xe.3](sase-1xe.3.md) | 0 |
