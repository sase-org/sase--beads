# Bead: sase-1w1.6 — Stop remote-attention echoes of bead gates and honor delivery rules for remote rows

[Bead Pages](../README.md) / [sase-1w1](README.md) / sase-1w1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1i2.md) · **Assignee:** `sase-1w1.6` · **Size:** large
**Created:** 2026-11-29 14:32:03 EST · **Closed:** 2026-11-30 08:22:45 EST
**Plan:** [202611/athena\_notification\_storm\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/athena_notification_storm_fixes.md)

## Description

remote_attention: remote bead-gate rows stop duplicating local gates, classify into the beads tab so tab rules apply, stay put on corroboration-only changes, and remote toasts honor delivery rules.

## Notes

[2026-11-30T12:21:18Z · sase-1w1.6.1.5] Acceptance phase `sase-1w1.6.1.5` completed read-only historical and retained-log verification.

Historical baseline from the audited `research:202611/athena_roost_sidecar_notification_storm/athena_roost_sidecar_notification_storm.md` report for 2026-11-28 (America/New_York): 6 remote-attention rows, 9 Telegram sends, including 4 for `bob-cli-rq`. The report's recent 500-row sample was 39 remote-attention rows, 37 with bead IDs in their titles.

The current retained notification snapshot (archive deduplicated by notification ID, current file taking precedence) reproduces the 6 rows. The outbound debug log has 9 matching row-ID selections across those 6 rows, including 4 `bob-cli-rq` selections. These are debug records emitted before the Telegram API call, so they are not delivery-success receipts and must not be reported as successful sends. No `tg_outbound` run/API result receipts remain for 2026-11-28. The same recent-sample reconstruction at the report cutoff (2026-11-29 07:35 America/New_York) returns 38/36, not 39/37; retain the report figures as historical and treat the one-row difference as unreproduced from the current snapshot.

Read-only baseline and post-install measurement command: run the same script with `MEASURE_DAY=2026-11-28` for the baseline or set it to the first complete local calendar day after installation. It deduplicates archived and current notification rows by ID, applies a half-open local-day window (including DST correctly), counts remote-attention rows separately from matching outbound-debug row-ID occurrences, and breaks out `bob-cli-rq`. The debug count remains an attempted/selected-row proxy only; successful delivery must be measured from retained API-success results if those are available.

\```sh
MEASURE_DAY=2026-11-28 python3 - <<'PY'
import datetime as dt
import json
import pathlib
import os
from zoneinfo import ZoneInfo

home = pathlib.Path.home()
tz = ZoneInfo("America/New_York")
day = dt.date.fromisoformat(os.environ["MEASURE_DAY"])
start = dt.datetime.combine(day, dt.time.min, tz).astimezone(dt.timezone.utc)
end = dt.datetime.combine(day + dt.timedelta(days=1), dt.time.min, tz).astimezone(dt.timezone.utc)
rows = {}
for path in (home / ".sase/notifications/notifications-archive.jsonl", home / ".sase/notifications/notifications.jsonl"):
    if path.exists():
        for line in path.open(encoding="utf-8"):
            try:
                row = json.loads(line)
            except Exception:
                continue
            if isinstance(row, dict) and isinstance(row.get("id"), str):
                rows[row["id"]] = row  # current file overrides archive duplicates

def stamp(row):
    try:
        value = dt.datetime.fromisoformat(row["timestamp"])
        return value.replace(tzinfo=dt.timezone.utc) if value.tzinfo is None else value
    except Exception:
        return None

remote = [row for row in rows.values() if row.get("action") == "RemoteAttention" and (value := stamp(row)) and start <= value.astimezone(dt.timezone.utc) < end]
titles = {row["id"][:8]: (row.get("action_data") or {}).get("gate_title", "") for row in remote}
blocks, current = [], None
log = home / ".sase/telegram/outbound_debug.log"
if log.exists():
    for line in log.open(encoding="utf-8", errors="replace"):
        if line.startswith("=== SEND @ "):
            if current is not None:
                blocks.append(current)
            current = {"day": line.split()[3], "ids": []}
        elif current is not None:
            parts = line.split()
            if len(parts) > 1 and len(parts[0]) == 8 and parts[1].startswith("sender="):
                current["ids"].append(parts[0])
if current is not None:
    blocks.append(current)
selected = [prefix for block in blocks if block["day"] == day.isoformat() for prefix in block["ids"] if prefix in titles]
print(f"date={day} timezone=America/New_York utc_window=[{start.isoformat()},{end.isoformat()})")
print(f"deduped_notifications={len(rows)} remote_attention_rows={len(remote)}")
print(f"outbound_debug_id_occurrences={len(selected)} distinct_remote_rows={len(set(selected))} bob-cli-rq_occurrences={sum(titles[prefix].startswith('bob-cli-rq') for prefix in selected)}")
PY
\```

[2026-11-30T13:09:36Z · toobig-ax.remote_attention.0] DISCOVERED ISSUE: During verification for the unrelated remote attention TUI split on 2026-11-30, just _lint-toobig failed because src/sase/dispatch/attention_inbox.py is 1,021 lines against the 1,000-line limit. The active remote-attention work is a credible cause: the file was 694 lines at 0386c59150, 896 at 7c4ad0ca05, and 1,021 after f82fbf5cb0, all remote-attention commits in this phase history. Split the dispatch module while preserving its public import surface, then rerun just _lint-toobig. This file was outside the current split and was left untouched.

[2026-11-30T13:23:00Z · sase-1w1.6.1.land] Completion evidence from the sase-1w1.6.1 land agent (child epic closed; this phase closed with it). Phase scope verified on master 30de41072d: (1) remote bead-gate rows stop duplicating local gates — Rust coverage policy suppresses covered echoes, never creates them, and quietly auto-dismisses existing ones; (2) unique remote bead rows classify into the beads panel so tab rules apply (Telegram regression sase-telegram a528aae proves tab: beads telegram: false skips them); (3) corroboration-only changes stay put via the semantic digest under the Rust store lock; (4) direct remote toasts resolve delivery rules. 264 focused Python tests and the sase-core context/gateway/inbox tests pass. Remaining pre-existing toast overlap between the durable arrival and followed-row paths is task sase-1w2, not part of this phase. Epic-symbols clean. sase-1w1 itself is left to its own land agent.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w1.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.6.md) | [sase-1w1.6](sase-1w1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w1.6.1.land][1] | Need the parent phase scope, notes (measurement baseline), and parent link | 2 |
| read-by | [agent:toobig-ax.remote_attention.0][2] | Inspect the discovered-issue note after shell quoting altered the submitted text | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.6.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-ax.remote_attention.0/README.md

<!-- sase:referenced-by:end -->
