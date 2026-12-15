# Bead: sase-1rl — Decide whether x on a running agent should open a fate chooser

[Bead Pages](../README.md) / sase-1rl

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1qz.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qz.land/README.md) · **Size:** large
**Created:** 2026-11-07 05:10:59 EST

## Description

Proposed by land phase sase-1qz.11 (note #3) of epic sase-1qz (Agent Hijack, plan:202611/agent_hijack.md), which deferred an "x-as-fate-chooser" revisit.

Today `x` on a running agent opens ConfirmKillModal, which offers kill or **h Hijack instead** (src/sase/ace/tui/modals/confirm_kill_modal.py, _kill_action_flow.py), and `,k` hijacks directly. The open question from the research report: should `x` instead present a fate chooser (kill and release, hijack and keep the workspace, cancel) as the default stop UX, or keep the current explicit mapping? Assess with usage evidence, decide, and implement if the answer changes behaviour.

---

\## Feature proposal

Assess whether x on a running agent should present a kill / hijack / cancel fate chooser by default instead of the current kill confirmation with an h Hijack choice, and implement the decision.

The hijack epic kept x's meaning unchanged by design and added hijack as an opt-in choice; changing the default stop UX is a separate product decision.

## Lineage

```mermaid
flowchart TD
    n0["sase-1rl: Decide whether x on a running agent should open a fate chooser [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1qz.land][1] | Verify follow-up link and status after timed-out command | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qz.land/README.md

<!-- sase:referenced-by:end -->
