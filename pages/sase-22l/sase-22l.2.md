# Bead: sase-22l.2 — Stop a broken sccache server from failing Rust builds

[Bead Pages](../README.md) / [sase-22l](README.md) / sase-22l.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pj--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pj.md) · **Assignee:** `sase-22l.2` · **Size:** medium
**Created:** 2026-12-21 17:55:09 EST
**Plan:** [202612/fix\_pressing\_recent\_task\_beads.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_pressing_recent_task_beads.md)

## Description

rust-cache: make the chezmoi rustc wrapper fall back to the real compiler when sccache itself fails, pin a durable server temp directory, and check whether athena still needs recovery (sase-1sp).

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-22l.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.2/README.md) | [sase-22l.2](sase-22l.2.md) | 0 |
