# Bead: sase-23q — sase agent hijack refuses running monitors that show a custom start status

[Bead Pages](../README.md) / sase-23q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23o](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23o/README.md) · **Size:** small
**Created:** 2026-12-22 21:57:21 EST

## Description

Found while checking stalled agents for sase-23o on athena, 2026-12-22 21:56 EST.

`sase agent hijack -e NAME` refuses every running monitor whose start status is a custom label. All seven live `WATCHING CI` monitors returned `refused (ineligible_status)` with "agent is not RUNNING, STARTING, or RETRYING", although each had a live supervisor, `monitor_state=running`, status bucket `Running`, and the workspace claim. The Agent Hijack glossary entry says an immediate hijack stops running monitors through the monitor adapter.

Likely cause, from reading the code at e1ba0e8461 (not confirmed with a test): `_status()` in `src/sase/agent/hijack/_facts_resolve.py` passes the listing row's display label through as the status. It maps only `RUNNING_DISPLAY_ALIAS_STATUSES` (plan handoff labels) back to `RUNNING`, so a monitor's own start label reaches the eligibility decision unchanged and is not a live status there.

Suggested fix: when the member is a monitor with `monitor_state=running` and a live process, resolve its status to `RUNNING` whatever its label. Check the default `MONITORING` label too; it was not tried here.

---

\## Bug

- **Location:** `src/sase/agent/hijack/_facts_resolve.py:_status`

1. Have a monitor running with a custom start status, for example one started for a CI wait that shows `WATCHING CI`.
2. Run `sase agent hijack -e <its session or member name>` (read-only).
3. It prints `refused (ineligible_status)`. Expected: `immediate`, through the monitor adapter.
Reproduced on 7 of 7 live monitors, including `bob-cli-13e--mon-0` and `tailnet-3f--mon-6`.


A wedged CI monitor cannot be hijacked and recovered in place; the remaining options stop it without a follow-up or release a workspace that may hold uncommitted work.

## Lineage

```mermaid
flowchart TD
    n0["sase-23q: sase agent hijack refuses running monitors that show a custom start status [open]"]
```
