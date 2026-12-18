# Bead: sase-207 — sase monitor start fails with pending handoff already exists in in-process successors of suffixed session members

[Bead Pages](../README.md) / sase-207

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1oa](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1oa/README.md) · **Size:** medium
**Created:** 2026-12-18 09:23:33 EST

## Description

\## Bug

- **Location:** `src/sase/monitor/store_lane.py:_pinned_caller_record, src/sase/axe/run_agent_exec.py, src/sase/axe/run_agent_exec_markers.py`

\### Root Cause

1. `src/sase/axe/run_agent_exec.py` (line 304) sets `os.environ["SASE_AGENT_NAME"] = ctx.agent_name` once before the execution loop. For a turn launched into an existing session (e.g. a monitor follow-up `sase-1yx.8.1.8.1.land--1`), `ctx.agent_name` is the suffixed member name rather than the session container.
2. When that turn stages a plan handoff (`.sase_handoff_staged.json` in `20261218082726`) and transitions in-process to a successor (`sase-1yx.8.1.8.1.land--code` in `20261218083726`), commit `7c70d5767e` gives the successor `agent_meta.name = "sase-1yx.8.1.8.1.land--code"` and `agent_meta.agent_session = "sase-1yx.8.1.8.1.land"`. `publish_phase_env()` (`src/sase/axe/run_agent_exec_markers.py`) updates `SASE_ARTIFACTS_DIR` and `SASE_AGENT_TIMESTAMP`, leaving `SASE_AGENT_NAME` stale at `"sase-1yx.8.1.8.1.land--1"`.
3. `src/sase/monitor/store_lane.py:_pinned_caller_record()` only accepts `SASE_ARTIFACTS_DIR` when `meta.name == caller`, `meta.agent_session == caller`, or `agent_session_base(meta.name) == caller`. None of those match when `caller` is a sibling suffixed member (`<session>--1`) and `meta` is `<session>--code` in `<session>`, so `_pinned_caller_record()` rejects the caller's own `SASE_ARTIFACTS_DIR` as foreign.
4. `resolve_caller_agent()` misses the pinned fast path (falling back to a ~12s full project scan) and matches exact `meta.name == caller` — returning the **predecessor** turn's artifacts directory (`20261218082726`), which still holds its adopted `.sase_handoff_staged.json`.
5. `stage_monitor()` (`src/sase/monitor/start_stage_persist.py`) and `resolve_creator()` (`src/sase/gate_turn/_transaction_creator.py`) then try to reserve/stage in the predecessor's directory and fail with `pending handoff already exists: .sase_handoff_staged.json`.

\### Reproduction

1. Run an in-process successor from a suffixed session member (e.g. monitor follow-up `<session>--1` proposes a tale plan that auto-approves in-process into `<session>--code`), so the live process has `SASE_AGENT_NAME=<session>--1` and `SASE_ARTIFACTS_DIR=<--code artifacts dir>` (`meta.name=<session>--code`, `meta.agent_session=<session>`).
2. Call `resolve_caller_agent(project, "<session>--1", artifacts_dir="<--code dir>")` or run `sase monitor start ...` from inside `--code`.
3. Observed on live session `sase-1yx.8.1.8.1.land` (2026-12-18):
   - In `20261218083726/tool_calls.jsonl` (13:59:11Z), `sase monitor start` exited 1 with: `sase monitor start: pending handoff already exists: .sase_handoff_staged.json`.
   - Direct call `resolve_caller_agent("gh_sase-org__sase", "sase-1yx.8.1.8.1.land--1", artifacts_dir=".../20261218083726")` took 12s and returned `.../20261218082726` (`meta.name = "sase-1yx.8.1.8.1.land--1"`).

\### Scope / Fix Direction

- Decide and align both halves of the contract:
  1. In `src/sase/monitor/store_lane.py:_pinned_caller_record()`, recognize when `caller` is a member of the same `agent_session` as the pinned record (while still rejecting genuinely foreign `SASE_ARTIFACTS_DIR` values from unrelated agents/sessions) so the pinned fast path succeeds even when `SASE_AGENT_NAME` names an earlier sibling member of the same in-process session.
  2. Check whether `publish_phase_env()` / in-process successor transitions (`run_agent_exec.py`, `run_agent_exec_markers.py`, `run_agent_successor_inprocess.py`) should also keep `SASE_AGENT_NAME` aligned with the current turn or session name (audit consumers such as `sase.agent.identity`, `sase.monitor.start_lane`, `sase.monitor.start_launch`, and `sase.gate_turn._transaction_creator` first so nothing assumes the launch member name stays fixed).
- Add regression tests in `tests/monitor/test_monitor_store.py`, `tests/monitor/test_monitor_start_fast_path.py`, and `tests/axe/test_session_member_successor_names.py` covering suffixed-member -> in-process-successor `sase monitor start` and `resolve_caller_agent`.


Any in-process successor launched from a suffixed session member (e.g. a monitor follow-up `--1` whose tale plan auto-approves into `--code`, or a `--code` turn handing off via pipe/questions) is completely unable to run `sase monitor start` or `sase gate`: both fail with `pending handoff already exists: .sase_handoff_staged.json` after a full project scan. In `sase-1yx.8.1.8.1.land--code`, this blocked monitor handoff and forced the agent to run a ~20-minute Rust/maturin build and test suite inline while holding a runner slot, making the agent appear stalled.

## Lineage

```mermaid
flowchart TD
    n0["sase-207: sase monitor start fails with pending handoff already exists in in-process successors of suffixed session members [open]"]
```
