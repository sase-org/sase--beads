# Bead: sase-1fq — tui\_perf.md: add sase-1ex rules for snapshot-reading keymaps, watcher-pure getters, and no super-chained Textual handlers

[Bead Pages](../README.md) / sase-1fq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ex.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ex.land.md) · **Size:** small
**Created:** 2026-10-03 12:17:12 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1f2][1] | Same note (tui_perf.md); sase-1ez rules pending there, so coordinate numbering and placement |
| related | [bead:sase-1fd][2] | Same note (tui_perf.md); Line-API ScrollView rule pending there |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1f2/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1fd/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `tui_perf.md`

Add three rules to tui_perf.md, learned from epic sase-1ex (prompt <space>/<ctrl+n/p> latency; proposed by sase-1ex.12 note #5 as the plan's required `tui_perf` memory follow-up). None exists in the current rule list (1-15).

1. **Keymaps read app-owned snapshots; they never validate on a keystroke.** A key handler peeks an immutable app-owned snapshot, which a single-flight off-thread worker builds and stat-token ticks keep fresh. It never calls a loader that validates or prunes on the event loop. Cold snapshot: show a hint or open blank, then apply a late fill only to an untouched session. Example: `LaunchableMruSnapshot` (`src/sase/ace/tui/launchable_mru.py`, `actions/_launchable_mru.py`) served `<ctrl+n/p>` and `<space>`, which had paid 18-73 ms warm and 0.45-8.5 s cold for `load_launchable_vcs_*_mru*(prune=True)` per press.
2. **Getters never stop, start, or join watchers.** A catalog or cache getter is pure bookkeeping. Grow inotify watch sets off the pump with `ArtifactWatcher.ensure_watches` and reconcile once. `ArtifactWatcher.stop()` wakes its `select` through a self-pipe, so stop never waits out the 0.5 s idle timeout. A getter that restarted the prompt-source watcher cost 80-470 ms per first project visit, and 2.8 s once live.
3. **Mixins must not super-chain Textual-dispatched handlers.** Textual already dispatches each class's own `on_mount` / `on_unmount` / `on_worker_state_changed` (and `_on_*`) once along the MRO. A mixin that also calls `super().on_mount()` or `getattr(super(), "on_mount")()` runs base bodies O(n^2) times (136 runs instead of 16 on PromptTextArea). Use cooperative `_prompt_mount`-style hooks dispatched once from one owner (`src/sase/ace/tui/widgets/_line_rendering.py`, sase-1ex.6).

## Lineage

```mermaid
flowchart TD
    n0["sase-1fq: tui_perf.md: add sase-1ex rules for snapshot-reading keymaps, watcher-pure getters, and no super-chained Textual handlers [ready]"]
```
