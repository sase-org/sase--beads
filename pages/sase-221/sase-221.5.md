# Bead: sase-221.5 — Worst-first single-file toobig\_split queue in bugyi-chops plus athena config

[Bead Pages](../README.md) / [sase-221](README.md) / sase-221.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7h.plan.md) · **Assignee:** `sase-221.5` · **Size:** medium
**Created:** 2026-12-21 11:57:05 EST
**Plan:** [202612/toobig\_split\_unwedge.md](https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md)

## Description

toobig-queue: in bugyi-chops, drop wait_on chaining, sort worst-first, add max_proposals, min_floor, and a (path, sha256) retry cooldown, use a strict > floor in %if, repair the four broken tests (sase-1gn); in chezmoi, move the job to run_every 10m with max_proposals 1 and refresh its descriptions.

## Dependencies

- **Blocks:** [sase-221.6](sase-221.6.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-221.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.5/README.md) | [sase-221.5](sase-221.5.md) | 0 |
