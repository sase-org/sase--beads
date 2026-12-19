# Bead: sase-20h — Render Legend Review wording for tier: legend gates in sase-telegram

[Bead Pages](../README.md) / sase-20h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-208.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.land/README.md) · **Size:** large
**Created:** 2026-12-18 19:51:56 EST

## Description

\## Feature proposal

In the linked sase-telegram repository, inspect action_data.get("plan_tier") == "legend" across src/sase_telegram/formatting.py, decision_keyboard.py, decision_receipt.py, and gate_completions.py (and related tests) to render "📜 Legend Review" wording and legend metadata alongside the existing EpicApproval transport.

Lives in the separate sase-telegram plugin repository; day-1 compatibility already works safely through the shared EpicApproval transport, so sase-208 intentionally deferred Telegram legend polish as an independent post-land follow-up.

## Lineage

```mermaid
flowchart TD
    n0["sase-20h: Render Legend Review wording for tier: legend gates in sase-telegram [open]"]
```
