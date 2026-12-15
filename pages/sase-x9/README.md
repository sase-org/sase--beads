# Bead: sase-x9 — tui\_perf.md rule 3 cites \_submit\_tracked\_proc, removed by the durable proc observer migration

[Bead Pages](../README.md) / sase-x9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.1g.final\_2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.1g.final_2/README.md) · **Assignee:** `sase-x9` · **Size:** small
**Created:** 2026-09-05 19:29:25 EDT · **Closed:** 2026-09-06 15:50:11 EDT

## Description

Rule 3 in `sase/memory/tui_perf.md` (line ~31) asserts that long-running work must be
submitted "as a tracked task via `_submit_tracked_proc()` (`proc_actions.py`)". That
symbol no longer exists in production code: commit `8c4840458` ("feat(ace): observe
durable procs read-only", bead sase-m9.3.1.4) moved ACE proc handling to a
supervisor-backed observer projection, and `src/sase/ace/tui/actions/proc_actions.py`
now defines only `ProcActionsMixin` (45 lines). `_submit_tracked_proc` survives only in
the test harness `tests/_agent_cleanup_proc_helpers.py:114`.

The production analogs are `_submit_launch_proc`
(`src/sase/ace/tui/actions/agent_workflow/_launch_procs.py:57`, `LaunchProcMixin`) and
`_submit_cleanup_proc` (`src/sase/ace/tui/actions/agents/_cleanup_procs.py:34`,
`CleanupProcMixin`), which delegate to `submit_agent_launch` / `submit_agent_cleanup`
in `agent_durable`.

Impact: agents following the tui_perf rules verbatim reference a dead symbol; the
`tailnet_fleet_federation` research report (202609) had to correct a researcher who
copied the stale citation into a design document.

Fix: update the rule to name the durable-submit path (`submit_agent_launch` /
`submit_agent_cleanup` via the proc mixins, observed read-only by ACE) instead of
`_submit_tracked_proc()`. Memory edits go through the `/sase_memory_write` flow.

---

\## Memory update

- **Path:** `tui_perf.md`

Replace the _submit_tracked_proc()/proc_actions.py citation in rule 3 with the current durable-submit path: _submit_launch_proc/_submit_cleanup_proc mixins delegating to submit_agent_launch/submit_agent_cleanup in agent_durable, observed read-only by ACE.

## Notes

[2026-09-06T19:50:11Z · sase-x9] Updated tui_perf.md rule 3 to replace the stale _submit_tracked_proc/_submit_proc citation with the durable proc submit paths (_submit_launch_proc/_submit_cleanup_proc delegating to submit_agent_launch/submit_agent_cleanup, Patch submit_patch_operation, ACE read-only observation); regenerated memory metadata with sase memory init --no-commit; verified focused LSP parity after refreshing the venv LSP binary; verified SASE_CORE_WHEEL=/home/bryan/.sase/cache/sase-core-wheels/b560fafefb512de77756a01ac54af3a23c9c52777588d60eb0f182edf6285f86/sase_core_rs-0.32.27-cp312-abi3-manylinux_2_39_x86_64.whl just check passed.

## Lineage

```mermaid
flowchart TD
    n0["sase-x9: tui_perf.md rule 3 cites _submit_tracked_proc, removed by the durable proc observer migration [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-x9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-x9/README.md) | [sase-x9](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ae1f91f`](https://github.com/sase-org/sase/commit/ae1f91fadda904720e3a364c724cecffd2853dc8) | docs(memory): update TUI durable proc guidance | [sase-x9](README.md) | 2026-09-06 15:52:08 EDT |
