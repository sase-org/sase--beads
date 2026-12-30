# Bead: sase-28x — escalation\_chop fails a strand incident as 'successor disappeared' while its recovery is still booting

[Bead Pages](../README.md) / sase-28x

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27s--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27s.md) · **Size:** large
**Created:** 2026-12-30 05:48:38 EST

## Description

`escalation_chop` can mark a strand incident `failed` with "successor disappeared" while the recovery it launched is alive.

Seen while fixing sase-27s (apollo, 2026-12-29). The recovery for `dev-3w.1.2` was submitted at 13:37:31. Its launch proc had finished, and the runner was waiting for a code swap to end before it wrote its name into `agent_meta.json`. At 14:02:57 the chop looked the planned successor up by name, found nothing, and failed the incident. The runner started at 14:03:42.

The lookup in `_reconcile_one` only knows a successor by its published name. With no name and a settled launch proc, two minutes of grace is all that separates "still booting" from "gone". The spawned process or its artifacts directory would tell them apart.

sase-27s made the recovery itself match a failed incident, so it can still stand down. It did not change this lookup.

Athena's ledger has five more incidents with the same reason. Their causes were not checked:

- 141c3ecb, sase-1zv.3 (2026-12-17)
- 1b3ff9c0, sase-1zz.6.4.2 (2026-12-19)
- d4924cc4 and f083a736, sase-1zz.6.4.2 (2026-12-26)
- 7188fb2f, dev-z.5.1.7 (2026-12-21)

---

\## Bug

- **Location:** `src/sase/scripts/_escalation_chop_reconcile.py::_reconcile_one (state "launched", successor is None)`

Launch a strand recovery and hold its runner before it publishes its name (for example during a code swap) for more than two minutes after the launch proc finishes, then run escalation_chop. The incident becomes failed / successor disappeared while the runner is alive.

The incident reads as failed, the stranded alert comes back, and a live recovery can no longer take over the bead at its claim, because only reserved or launched incidents may.

## Lineage

```mermaid
flowchart TD
    n0["sase-28x: escalation_chop fails a strand incident as 'successor disappeared' while its recovery is still booting [ready]"]
```
