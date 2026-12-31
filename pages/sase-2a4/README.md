# Bead: sase-2a4 — Repair rebase conflicts in generated files by regenerating them during host completion

[Bead Pages](../README.md) / sase-2a4

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.land/README.md) · **Size:** large
**Created:** 2026-12-31 11:24:27 EST

## Description

A prepared host completion commits after a passing check without a model turn. When
master moved and the rebase conflicts, it needs a recovery agent, even if the only
conflict is in a file that a command generates. Regenerating that file is the whole
repair.

Seen in one epic:

- sase-26h.1.5 (note 8): the full check had passed, then the rebase onto 721310ed64
  conflicted in the generated config reference under `docs/reference/config/`. The agent
  rendered it again from the merged schema.
- sase-26h.1.9 (note 7): in bob-cli only the generated line and token counts of
  `sase/memory/README.md` conflicted. `sase memory init` was the repair. These counts
  conflict whenever two agents edit memory at the same time.

Both cost a recovery turn, and the first one also a new full check.

Suggested direction: let a repository declare its generated paths and the command that
renders them. On a conflict that touches only such paths, take the upstream version, run
the command and continue the rebase. Anything else still goes to an agent.

sase-271 is about reporting such a conflict honestly. This task is about not needing the
turn.

---

\## Feature proposal

Host completion should resolve a rebase conflict that touches only generated files by running the command that renders them.

It concerns the commit finalizer, which epic sase-26h.1 does not touch.

## Lineage

```mermaid
flowchart TD
    n0["sase-2a4: Repair rebase conflicts in generated files by regenerating them during host completion [open]"]
```
