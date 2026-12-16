# Bead: sase-1zb — Keep a monitor member from inheriting its creator’s launch scratch key

[Bead Pages](../README.md) / sase-1zb

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.land/README.md) · **Size:** small
**Created:** 2026-12-16 08:00:18 EST

## Description

\## Bug

- **Location:** `src/sase/turns/member.py create_agent_session_turn_member, src/sase/axe/run_agent_helpers_artifacts.py create_followup_artifacts and src/sase/agent/_user_kill_tree.py _recorded_scratch_key`

Proposed by sase-1yx.2.1.4.1.1 note 2 and sase-1yx.2.1.4.1.3 note 3. Run probe_monitor in the attached fixture from the checkout. At a7bc52cf64 a new --mon from base_meta with launch_scratch_key=creator-key yields monitor creator-key in the termination reader. bd99aba1c8 added copy_runner_boot_meta at follow-up creation. It copies the key even with stamp_creating_process=False, and only the gate role drops it.

Generic tree termination can select unrelated creator processes by this key. Drop the inherited key for new monitor members, ignore it on legacy monitor metadata in the termination reader, and cover both with fixtures. Preserve ordinary agent keys, monitor-specific stop and follow-up scratch cleanup.

## References

- file:explicit:358f1b18b36bcfe36258461a

## Lineage

```mermaid
flowchart TD
    n0["sase-1zb: Keep a monitor member from inheriting its creator’s launch scratch key [open]"]
```
