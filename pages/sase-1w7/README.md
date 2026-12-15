# Bead: sase-1w7 — Show tool activity in an empty Reply card before assistant text arrives

[Bead Pages](../README.md) / sase-1w7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1w3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w3.land.md) · **Size:** large
**Created:** 2026-12-01 16:59:13 EST

## Description

Proposed by sase-1w3.4 note #1. At 5c1291d83d, _live_reply_follow.py uses a static Waiting for agent response placeholder, and _agent_display_render_main.py uses that placeholder whenever chunks/live reply are absent even if tool_calls.jsonl has activity. Design a provider-neutral empty state using the existing structured tool timeline (for example tool count, last tool target, elapsed time), refreshing through the existing live reply region. Switch to normal reply chunks as soon as text arrives. Do not scrape provider stdout or add provider-specific rendering branches. Needs a small presentation design and targeted live-refresh/visual coverage; size large because the rendering/refresh contract should be planned first. Search across feature and all task types and the recent task sweep found no duplicate; active historical freshness epics do not cause the existing placeholder behavior.

---

\## Feature proposal

Render structured tool activity in the Reply card while a running agent has no assistant text.

Explicitly deferred by the agy live-streaming plan; this is cross-provider presentation polish and not required for agy stream-json artifacts or display-only thoughts.

## Lineage

```mermaid
flowchart TD
    n0["sase-1w7: Show tool activity in an empty Reply card before assistant text arrives [ready]"]
```
