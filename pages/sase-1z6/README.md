# Bead: sase-1z6 — Turn-backed gates that omit gate\_timeout\_seconds silently time out after 24 h, though /sase\_gate says omitting means wait forever

[Bead Pages](../README.md) / sase-1z6

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tailnet-34.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.tailnet-34.land/README.md) · **Size:** small
**Created:** 2026-12-15 22:56:09 EST

## Description

\## Bug

- **Location:** `src/sase/notification_gates/model_request.py (GATE_TURN_DEFAULT_TIMEOUT_SECONDS default for turn blocks)`

`src/sase/notification_gates/model_request.py` (around line 336) sets `timeout = GATE_TURN_DEFAULT_TIMEOUT_SECONDS` (24 h, defined in `model_turn.py`) whenever a request has a `turn` block and omits `gate_timeout_seconds`. The `/sase_gate` skill says to "omit it only when the request should remain pending until it is answered or cancelled".

To reproduce, stage any custom gate with a `turn` block and no `gate_timeout_seconds`. The stored request gets an 86400 s timeout. tailnet-34.2's first rename gate (`custom-21faded9-3662-49fd-9472-419ce05ad68d`) did, although its plan said to omit the field so the gate would wait however long Bryan was away.


Plans and agents that follow the skill to get a gate that never expires get a 24 h one instead. An owner away for more than a day loses the gate to its timeout branch. tailnet-34 had to use a 30-day timeout as a stand-in for no timeout. Either allow an explicit untimed turn-backed gate, or document the 24 h default (and how to get a longer one) in /sase_gate and the gate docs.

## Lineage

```mermaid
flowchart TD
    n0["sase-1z6: Turn-backed gates that omit gate_timeout_seconds silently time out after 24 h, though /sase_gate says omitting means wait forever [open]"]
```
