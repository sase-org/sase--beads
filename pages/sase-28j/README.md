# Bead: sase-28j — A monitor policy branch loses its own next\_action to the shared --next

[Bead Pages](../README.md) / sase-28j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 22:52:06 EST

## Description

\## Bug

- **Location:** `src/sase/monitor/followup.py:launch_followup_agent (next_action = next_action_override or intent or meta)`

Start a monitor with both -P and --next, where the failed branch of the policy has its own next_action, and let the command fail. The follow-up prompt has the shared step and not the one of the failed branch. docs/reference/automation/monitors.md says that an explicit branch overrides the shared --next. Root cause: the start intent holds the shared step, and launch_followup_agent reads it before the metadata. sase-252.1.6 passes next_action_override for commands that a restart cut off, so only that path is right.

A follow-up agent gets the wrong instructions after an ordinary failure or timeout. Suggested fix: pass the chosen branch's step as next_action_override on every settlement, and check model and evidence for the same mistake.

## Lineage

```mermaid
flowchart TD
    n0["sase-28j: A monitor policy branch loses its own next_action to the shared --next [open]"]
```
