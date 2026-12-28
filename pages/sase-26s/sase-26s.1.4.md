# Bead: sase-26s.1.4 — Measure SASE's CPU and memory on macOS

[Bead Pages](../README.md) / [sase-26s.1](sase-26s.1.md) / sase-26s.1.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26s.plan.md) · **Assignee:** `sase-26s.1.4` · **Size:** small
**Created:** 2026-12-28 15:53:19 EST
**Plan:** [202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

## Description

mac-recipe: add a macOS measurement recipe to the performance runbook and record the Mac's numbers before any fix.

## Notes

[2026-12-28T22:22:32Z · sase-26s.1.4--1] Added macOS idle-host measurement recipe and 30-minute MacBook baseline (2026-12-28 16:36:18-17:06:18 EST, Apple M1 8 GiB, macOS 26.5 build 25F71, battery 37%->22%, sase cfed2bef47 / sase-core fdbdf13c, post-sase-26r & pre-sase-26s.1, TUI open/idle, AGENTS_SEEN=none, STABLE=True) to docs/contribute/perf-runbook.md. Baseline before: SASE total 99.39% of 1 core (23.73% own + 75.66% children), 1970.2 MiB (1.92 GiB) across 19 live procs, 31.60 job starts/min (84% no-op); tmux (outside SASE) 21.52% CPU (12.2 MiB). Monitor: mn0xtd82c6fk.

## Dependencies

- **Blocks:** [sase-26s.1.6](sase-26s.1.6.md) ◐ · ⧖ 2026-12-28
- **Blocks:** [sase-26s.1.7](sase-26s.1.7.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26s.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26s.1.4.md) | [sase-26s.1.4](sase-26s.1.4.md) | 0 |
