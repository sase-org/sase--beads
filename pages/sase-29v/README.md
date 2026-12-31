# Bead: sase-29v — Retire scheduled\_agents\_require\_standing\_task

[Bead Pages](../README.md) / sase-29v

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `scheduled_agents_require_standing_task`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.1.13](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.13/README.md) · **Size:** small
**Created:** 2026-12-31 07:34:26 EST

## Flag

- **Key:** `scheduled_agents_require_standing_task`
- **Remove by date:** `2027-03-31`
- **Remove by release:** `v0.22.0`
- **Due states:** `live`, `soon`, `due`

## Description

Refuse scheduled job agent launches when the job names no standing task.

---

\## Feature flag `scheduled_agents_require_standing_task` · sunset

- **On:** Refuse scheduled job proposed_launches when the job names no standing task, recording an action_failed error and notifying once per job.
- **Off:** Allow scheduled job proposed_launches without a standing task, launching as before with a warning in the job run log.

**Remove when:** Every scheduled job that proposes agents across athena, apollo, and hypnos has run through a standing task with no rollbacks needed.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Lineage

```mermaid
flowchart TD
    n0["sase-29v: Retire scheduled_agents_require_standing_task [open]"]
```
