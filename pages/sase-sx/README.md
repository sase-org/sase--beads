# Bead: sase-sx — Retire provider\_drain

[Bead Pages](../README.md) / sase-sx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `provider_drain`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-su.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-su.3/README.md) · **Size:** small
**Created:** 2026-08-24 12:25:08 EDT · **Closed:** 2026-10-10 16:39:05 EDT

## Flag

- **Key:** `provider_drain`
- **Remove by date:** `2026-11-22`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Description

Hard-disabling an LLM provider drains it: a usage-limit disable submits a durable 'sase agent drain' proc that relaunches the agents that provider stranded and sends one enriched usage-limit notification naming what moved and what did not, and a manual disable in Launch Control offers the same relaunch.

---

\## Feature flag `provider_drain` · beta

- **On:** Hard-disabling an LLM provider drains it: a usage-limit disable submits a durable 'sase agent drain' proc that relaunches the agents that provider stranded and sends one enriched usage-limit notification naming what moved and what did not, and a manual disable in Launch Control offers the same relaunch.
- **Off:** No drain is submitted from either path; a usage-limit disable sends today's notification unchanged and Launch Control shows no relaunch prompt. The 'sase agent drain' CLI stays available for a manual drain.

**Remove when:** Automatic drains have run for a full minor release without a wrong relaunch, the stranded and skip reporting has needed no reinterpretation, and no path still depends on the un-enriched notification text.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-08T11:56:26Z · 0y5] On branch changed: a manual hard disable in Launch Control now submits the drain automatically (start and completion toasts) instead of prompting; the prompt modal was deleted.

[2026-10-10T20:39:05Z · sase-1jc.11] Retired provider_drain per epic sase-1jc user authorization (clean slate, all-enabled behavior). Removed _provider_drain_enabled and _provider_drain_flag_enabled; usage-limit and Launch Control hard disables now unconditionally submit durable automatic drains with deduplication, stranded/skipped outcomes, enriched notification, and start/completion toasts. Drain, enforcement, notification, modal, and fakey e2e suites reworked to unconditional drains and passing.

## Lineage

```mermaid
flowchart TD
    n0["sase-sx: Retire provider_drain [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0y5--2][1] | check flag bead note for auto-drain plan | 1 |
| read-by | [agent:sase-1jc.11][2] | Need dossiers for runtime-controls retirement | 1 |
| read-by | [agent:sase-1jc.12][3] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0y5.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.11/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->
