# Bead: sase-1w1.8 — Give the Telegram network\_degraded notice a grace window

[Bead Pages](../README.md) / [sase-1w1](README.md) / sase-1w1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1i2.md) · **Assignee:** `sase-1w1.8` · **Size:** small
**Created:** 2026-11-29 14:32:04 EST · **Closed:** 2026-11-29 15:52:33 EST
**Plan:** [202611/athena\_notification\_storm\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/athena_notification_storm_fixes.md)

## Description

telegram_grace: sase-telegram's DegradedTracker raises the network_degraded notice only once an outage outlasts a grace window, so sub-minute flaps log without paging; credential failures still page at once.

## Notes

[2026-11-29T20:51:59Z · sase-1w1.8] BEFORE: 4 dismissed telegram-degraded:receiver:network_degraded rows on athena (2026-11-21, 11-22, 11-26, 11-28T23:48:58Z / 18:48 EST 35s flap). Remeasure after install: python3 -c "import json; from pathlib import Path; rows=[];
[rows.extend(json.loads(l) for l in p.open() if l.strip()) for p in (Path.home()/chr(46)+\"sase/notifications/notifications.jsonl\", Path.home()/chr(46)+\"sase/notifications/notifications-archive.jsonl\") if p.exists()];
print(sum(1 for n in rows if n.get(\"dedup_key\")==\"telegram-degraded:receiver:network_degraded\"))"  — expected: still 4 historical rows; new sub-2min flaps must not add a row.

[2026-11-29T20:52:13Z · sase-1w1.8] REMEASURE after install: count rows with dedup_key telegram-degraded:receiver:network_degraded in ~/.sase/notifications/notifications.jsonl and notifications-archive.jsonl. Expected: still the 4 historical dismissed rows; a flap shorter than 120s must not add a fifth.

[2026-11-29T20:52:18Z · sase-1w1.8] PROPOSED FOLLOW-UP: close sase-1uh — telegram AGENTS.md architecture list now includes src/sase_telegram/degraded.py (120s network notice grace).

[2026-11-29T20:52:33Z · sase-1w1.8] Verified: DegradedTracker defers network_degraded notices for 120s; 35s flaps log and recover without paging; a 3-minute outage raises one notice and settles it; credential_unavailable still pages immediately; legacy notice_id records stay already-raised. tests/test_degraded.py, test_receiver_degraded.py, and test_outbound.py pass; sase tool run check succeeded in sase-telegram. Docs (inbound/outbound/architecture) and AGENTS.md updated. No leftover --epic-symbol rows.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w1.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.8/README.md) | [sase-1w1.8](sase-1w1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-telegram | [`sase-telegram@171ce24`](https://github.com/sase-org/sase-telegram/commit/171ce24cb8566f436d940ffac35fa94fc0726e4e) | fix(telegram): grace network\_degraded notices for 120s | [sase-1w1.8](sase-1w1.8.md) | 2026-11-29 15:53:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w1.8][1] | Need issue notes and remaining work | 4 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.8/README.md

<!-- sase:referenced-by:end -->
