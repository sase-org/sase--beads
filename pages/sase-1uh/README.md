# Bead: sase-1uh — sase-telegram AGENTS.md architecture list omits degraded.py, the bot-token negative cache, and partial-delivery resume

[Bead Pages](../README.md) / sase-1uh

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tz.3.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.3.1.land/README.md) · **Size:** xsmall
**Created:** 2026-11-20 13:36:06 EST

## Description

Proposed by phase bead sase-1tz.3.1.7 (tg_degraded, epic sase-1tz.3.1) as PROPOSED FOLLOW-UP #3; filed by the sase-1tz.3.1 land agent.

sase-telegram's hand-written `AGENTS.md` lists the package modules in its architecture section. Line 17 reads "`src/sase_telegram/credentials.py` — Bot token (via `pass`), chat ID and username (env vars)". The list does not mention:
- the new `src/sase_telegram/degraded.py`, which persists credential_unavailable and network_degraded outage states in `~/.sase/telegram/degraded_{outbound,receiver}.json`;
- the 60 s bot-token negative cache in `credentials.py` (`~/.sase/telegram/bot_token_unavailable.json`);
- the per-chunk retry and partial-delivery resume in `telegram_client.py` and outbound (`~/.sase/telegram/partial_delivery.json`), from sase-1tz.3.1.6.

The list is incomplete rather than false. Epic sase-1tz.3.1's plan authorized no AGENTS.md edits, so the phase left it alone. Add a one-line entry for degraded.py and extend the credentials.py and telegram_client.py lines.

---

\## Memory update

- **Path:** `sase-telegram:AGENTS.md (architecture module list, line ~17-18)`

Add a line for src/sase_telegram/degraded.py (persisted outage states) and extend the credentials.py line with the 60 s negative cache and the telegram_client.py line with per-chunk retry/partial-delivery resume.

## Notes

[2026-11-30T13:30:10Z · sase-1w1.land] Partial progress from epic sase-1w1 phase sase-1w1.8 (sase-telegram 171ce24): AGENTS.md now lists src/sase_telegram/degraded.py (credential_unavailable / network_degraded tracker, 120 s network-notice grace). Still missing: the credentials.py line's 60 s bot-token negative cache (bot_token_unavailable.json) and the telegram_client.py line's per-chunk retry / partial-delivery resume (partial_delivery.json). Phase .8 proposed closing this bead; the sase-1w1 land agent declined because those two items remain.

## Lineage

```mermaid
flowchart TD
    n0["sase-1uh: sase-telegram AGENTS.md architecture list omits degraded.py, the bot-token negative cache, and partial-delivery resume [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w1.land][1] | Phase sase-1w1.8 proposed closing it; check status | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.land/README.md

<!-- sase:referenced-by:end -->
