# Bead: sase-1w1.8 — Give the Telegram network\_degraded notice a grace window

[Bead Pages](../README.md) / [sase-1w1](README.md) / sase-1w1.8

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1i2.md) · **Assignee:** `sase-1w1.8` · **Size:** small
**Created:** 2026-11-29 14:32:04 EST
**Plan:** [202611/athena\_notification\_storm\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/athena_notification_storm_fixes.md)

## Description

telegram_grace: sase-telegram's DegradedTracker raises the network_degraded notice only once an outage outlasts a grace window, so sub-minute flaps log without paging; credential failures still page at once.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w1.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.8/README.md) | [sase-1w1.8](sase-1w1.8.md) | 0 |
