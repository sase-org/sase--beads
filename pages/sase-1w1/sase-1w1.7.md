# Bead: sase-1w1.7 — Compare notification tab timestamps as instants

[Bead Pages](../README.md) / [sase-1w1](README.md) / sase-1w1.7

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1i2.md) · **Assignee:** `sase-1w1.7` · **Size:** small
**Created:** 2026-11-29 14:32:04 EST
**Plan:** [202611/athena\_notification\_storm\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/athena_notification_storm_fixes.md)

## Description

tab_times: sase-core notifications/tabs.rs parses RFC3339 timestamps to instants in is_smaller and donation_wins, so -05:00 and +00:00 rows order correctly.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.7/README.md) | [sase-1w1.7](sase-1w1.7.md) | 0 |
