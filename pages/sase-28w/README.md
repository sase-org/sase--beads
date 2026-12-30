# Bead: sase-28w — sase memory init --check fails an agent for a new memory file that only the host may commit

[Bead Pages](../README.md) / sase-28w

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27k.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.land/README.md) · **Size:** small
**Created:** 2026-12-30 05:47:51 EST

## Description

Proposed by sase-27k.1.6 (note 1), epic sase-27k.1. The check is deliberate; its interaction with host-owned completion is the problem.

`tracking_blockers_for_root` fails every managed memory file that git does not track. An agent never commits its own work: the host does that after the turn. So an agent that adds a memory strand with `sase memory init` cannot pass `just validate` until it runs `git add` on the new file, and the message only says "commit this file", which an agent must not do.

Fix direction, either one:
- `sase memory init` runs `git add -N` on managed files it creates
- inside an agent run, `--check` accepts new managed files that are not ignored

---

\## Bug

- **Location:** `src/sase/main/init_memory/tracking.py:tracking_blockers_for_root`

Inside an agent run, add a new strand under sase/memory/decisions/, run sase memory init, then sase memory init --check. It reports UNTRACKED managed memory file until git add is run on the strand.

Every agent that adds a memory note hits a failing just validate whose message asks for a commit the agent must not make.

## Lineage

```mermaid
flowchart TD
    n0["sase-28w: sase memory init --check fails an agent for a new memory file that only the host may commit [open]"]
```
