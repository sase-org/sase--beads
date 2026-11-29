# Bead: sase-1w1.4 — Turn silent sidecar connect and sync failures into one actionable row each

[Bead Pages](../README.md) / [sase-1w1](README.md) / sase-1w1.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1i2.md) · **Assignee:** `sase-1w1.4` · **Size:** medium
**Created:** 2026-11-29 14:32:03 EST
**Plan:** [202611/athena\_notification\_storm\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/athena_notification_storm_fixes.md)

## Description

sidecar_alerts: the connect leg records a typed repo-missing reason with its remedy, the protection label shows that remedy, and connect or role-sync streaks raise one standing row each that clears on recovery.

## Notes

[2026-11-29T19:52:14Z · sase-1w1.4] MEASURE: sidecar_auto_sync_schedule.json before-counters — 30 entries; roost:__connect__ failures=98 (legacy, no last_reason); bob-cli:plans failures=96; sase:plans failures=1531; announced_connect=0 announced_skip=0. New last_reason/last_status fields are empty on live entries until the next chop tick writes them.

[2026-11-29T19:52:20Z · sase-1w1.4] SCAN: enabled-project primary plans clones have one untracked *.plan-decisions.json: sase sase/repos/plans/202610/closed_bead_launch_attach.plan-decisions.json (mtime 2026-10-16 13:03, older than sase-1rg.4 2026-11-06). No sheet newer than sase-1rg.4. Gate will add/commit/push that one file. Hands off bob-cli (sase-1vu).

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.4/README.md) | [sase-1w1.4](sase-1w1.4.md) | 0 |
