# Bead: sase-265 — Telegram launch card loses its name and buttons when the agent is slow to claim a name

[Bead Pages](../README.md) / sase-265

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-25a.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.land/README.md) · **Size:** medium
**Created:** 2026-12-27 19:42:35 EST

## Description

Proposed by `sase-25a.1.1` (note #6) and again by `sase-25a.1.8` (note #4); filed by `sase-25a.1.land`. The code is in the linked `sase-telegram` repository and is older than that epic.

After a launch from Telegram, `_launch_agents_with_notifications` waits up to 8 seconds for the new agent to write its name to `agent_meta.json` (`_resolve_launch_result_agent_name`). When the agent is slower, `_send_launch_notification` sends the card without a name, without Fork, Wait, Kill and Retry, and without a `kill-` pending action. Bryan then cannot stop that agent from the message.

Seen twice, on two machines: on apollo, launch 20261227094927 was spawned at about 14:49:31 UTC and its runner started at 14:50:50. On the Mac, PID 54914 logged "result.agent_name unset and agent_meta.json poll timed out" at 23:10 UTC on 2026-12-27, although the agent ran as `19--0`.

The wait also runs inside the update handler, so the receiver handles nothing else for up to 8 seconds per launched agent.

Possible fix: send the card at once, then edit in the name and the buttons when the name is claimed.

---

\## Bug

- **Location:** `sase-telegram src/sase_telegram/inbound_handlers/agent_launch.py:_resolve_launch_result_agent_name`

Launch an agent from Telegram on a busy machine, so that its runner needs more than 8 seconds to claim a name. The receiver logs 'agent_meta.json poll timed out' and the card has no name and no buttons.

The agent cannot be killed, forked, waited on or retried from its launch card.

## Lineage

```mermaid
flowchart TD
    n0["sase-265: Telegram launch card loses its name and buttons when the agent is slow to claim a name [open]"]
```
