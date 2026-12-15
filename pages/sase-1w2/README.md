# Bead: sase-1w2 — New followed remote attention toasts twice: durable arrival toast plus direct followed toast

[Bead Pages](../README.md) / sase-1w2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1w1.6.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.6.1.land/README.md) · **Size:** medium
**Created:** 2026-11-30 08:20:08 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1w1.6.1.4][1] | Proposing phase: toast_policy made both remote toast paths honor delivery rules but left them separately deduped |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1w1/sase-1w1.6.1.4.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-1w1.6.1.4 (toast_policy) as PROPOSED FOLLOW-UP #1; confirmed by the sase-1w1.6.1 land agent from source on master 30de41072d.

A brand-new pending remote attention request on a *followed* remote agent is announced through two independent paths, each with its own dedupe domain:

1. Inventory path: `RemoteAttentionMixin` polls `fetch_remote_attention_inventory` -> `reconcile_remote_attention_inbox` (`src/sase/dispatch/attention_inbox.py`) creates a durable unread `RemoteAttention` row. The next notification poll treats it as an arrival and toasts it via `format_batch_toasts` plus the tick sound (`src/sase/ace/tui/actions/agents/_notification_polling.py`, `toasted_notifications`), deduped by the durable activity cursor.
2. Followed-row path: `_fleet_refresh` -> `_announce_remote_attention` -> `_decide_followed_attention_toasts` (`src/sase/ace/tui/actions/agents/_remote_attention.py`) projects the same notification, persists the notice ledger (`src/sase/dispatch/attention_notices.py`, `attention_notices.json`), resolves delivery rules, and calls `self.notify`, deduped only by the notice ledger.

Nothing correlates the two, so when the resolved delivery has `toast: true` the user sees two toasts for one semantic event (one with sound, one without). Pre-existing: before the sase-1w1.6.1 epic the direct path called `self.notify` unconditionally alongside the same durable inbox. The epic made both paths honor delivery rules and semantic dedupe but kept them separate (its plan: "Direct toasts add no extra sound; the durable arrival path continues to apply the configured sound rule").

Candidate remediations (pick one, keep delivery-rule and mute/snooze semantics): skip the direct toast for requests the durable inbox already owns (same origin/request identity), or drop durable arrival toasts for `RemoteAttention` rows and let the direct path own the toast. Either way keep corroboration quiet and keep keys on full (origin, request) identity.

---

\## Bug

- **Location:** `src/sase/ace/tui/actions/agents/_remote_attention.py:_decide_followed_attention_toasts and src/sase/ace/tui/actions/agents/_notification_polling.py toasted_notifications`

Enroll a remote host, follow one of its agents, and let it raise a new bead or question gate whose delivery resolves toast: true. On the next TUI refresh the followed-row path toasts via self.notify and, once the inventory reconcile writes the durable RemoteAttention row, the notification poll toasts it again as an arrival. Code reading: neither _decide_followed_attention_toasts nor the arrival toast loop consults the other's dedupe state.

Every new followed remote attention request produces two toasts for one event, half-defeating the sase-1w1 notification-storm work; low severity, user-visible noise.

## Lineage

```mermaid
flowchart TD
    n0["sase-1w2: New followed remote attention toasts twice: durable arrival toast plus direct followed toast [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Evaluating bug task beads for ranked fix list | 2 |
| read-by | [agent:research.6j.mus][2] | Review task beads for real bugs for epic ranking | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md

<!-- sase:referenced-by:end -->
