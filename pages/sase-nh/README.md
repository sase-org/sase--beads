# Bead: sase-nh — Open Launch Control from usage-limit disable notifications

[Bead Pages](../README.md) / sase-nh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-n4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-n4.land.md) · **Size:** medium
**Created:** 2026-08-16 14:10:32 EDT · **Closed:** 2026-08-24 13:26:34 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ob][1] | usage-limit notifications, not this TemporaryProviderDisable equality assertion. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ob/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY: phase bead sase-n4.3 of epic sase-n4. The new llm.usage_limit notification in src/sase/notifications/senders.py intentionally ships without an action under the original phase's documented fallback. Add a real, handled notification action that opens Launch Control / the Models panel: define the action and action_data on notify_provider_usage_limit_disabled, route it through src/sase/ace/tui/actions/agents/_notification_modal_flow.py and the notification modal action-support vocabulary, add a focused handler using the existing open_models_panel app action, and cover sender composition plus modal dispatch so selecting the notification never falls into the unsupported-action warning. This is an optional navigation enhancement, not required for sase-n4 correctness.

## Lineage

```mermaid
flowchart TD
    n0["sase-nh: Open Launch Control from usage-limit disable notifications [closed]"]
```
