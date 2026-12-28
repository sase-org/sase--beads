# Bead: sase-26p — A code swap that lands while a runner waits for a slot still tears its imports

[Bead Pages](../README.md) / sase-26p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26o](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26o/README.md) · **Size:** large
**Created:** 2026-12-28 11:36:45 EST

## Description

Options to weigh when planning:

- Run the preload before `wait_for_runner_slot`. Measured on athena: about 1 s, and RSS grows from 90 MB to 143 MB per queued runner before idle trimming.
- Start the runner again in a fresh process when a swap completed while it was queued, keeping its place in the queue.

`sase-1jd` would not catch this: every module here was imported before the provider turn, just on the wrong side of a swap. `sase-1je` would make it impossible.

---

\## Bug

- **Location:** `src/sase/axe/_run_agent_runner_admission.py:_admit_and_launch; src/sase/axe/run_agent_runner_launch.py (preload_post_gate_modules call)`

Observed on athena on 2026-12-28 with phase agent `sase-260.1.4`:

1. The runner came back from the lean dependency waiter at 08:46 and loaded its modules from `63ce7afed2`.
2. It printed `Waiting for a runner slot` and stayed in that queue as a full process.
3. At 09:08 the live checkout moved to `c70d3aa958`, which adds `has_reboot_stop` to `sase.agent._user_kill_intent` (`32c964c542`) and calls it from `sase.turns.finish_boundary`.
4. At 09:17 the runner got its slot and only then ran `preload_post_gate_modules()`. `finish_boundary` was not loaded yet, so it came from the new source. `_user_kill_intent` was already cached from the old source.
5. At 10:38 the turn ended with `cannot import name 'has_reboot_stop' from 'sase.agent._user_kill_intent'`, and the staged handoff was held with `finalizer result is unreadable`.

To reproduce: import the runner entry modules, swap the source to a revision where a preloaded module needs a new name from an already cached one, run `preload_post_gate_modules()`, then call the function.

`_defer_start_across_code_swap()` only covers a swap that is live when the process starts. The preload only covers swaps after the queue. Nothing covers the queue itself.


Any runner that queues for a slot across a `sase update` can do all of its work and then fail while finishing, with nothing committed. Here that lost a 1h52m turn; its edits survived only in a rescue snapshot.

## Lineage

```mermaid
flowchart TD
    n0["sase-26p: A code swap that lands while a runner waits for a slot still tears its imports [open]"]
```
