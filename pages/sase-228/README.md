# Bead: sase-228 — sase-core spawn\_prepared\_detached\_process leaves runners as direct children of the admission coordinator; double-fork it and drop sase's Python reaper

[Bead Pages](../README.md) / sase-228

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-221.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.land/README.md) · **Size:** medium
**Created:** 2026-12-21 15:24:23 EST

## Description

\## Bug

- **Location:** `sase-core crates/sase_core_py/src/agent_launch/mod.rs spawn_prepared_detached_process; sase src/sase/agent/launch_admission_engine.py _reap_spawned_runners`

`spawn_prepared_detached_process` in sase-core `crates/sase_core_py/src/agent_launch/mod.rs` (~line 1079) runs one `Command::spawn()` and returns the `Child`, so every runner a detached launch-admission coordinator dispatches is a direct child of that long-lived coordinator. With no double-fork and no Rust-side reap, an exited runner stays a zombie under the coordinator until something calls `waitpid` on it.

sase epic sase-221 phase sase-221.2 (commit 1e0a539e6d) added a Python-side stopgap: `AdmissionEngine._reap_spawned_runners` in `src/sase/agent/launch_admission_engine.py` calls `waitpid(pid, WNOHANG)` on each runner PID the coordinator spawned, after every dispatch and at idle boundaries, and never calls `waitpid(-1)`. That phase's PROPOSED FOLLOW-UP #1, and the sase-221 plan's non-goals (citing decisions:rust-core-required), record the root fix: make `spawn_prepared_detached_process` double-fork (or otherwise detach so the coordinator never owns runner children), then move sase's `sase-core-revision.txt` CI pin past that sase-core commit (see docs/rust_backend.md) and delete the Python reaping helper.

To reproduce: launch a typed chop batch that leaves the detached coordinator running and let a runner exit, then check `ps -o pid,stat,ppid` for `Z` children of the coordinator PID. On sase builds before 1e0a539e6d this showed zombies; after it, the Python reaper hides them.


Coordinators that run for hours collect zombie runner children unless sase's Python reaper runs. Zombies also delay `pid:`-identity settlement checks that probe `/proc`. This is low urgency today because the sase-221.2 reaper mitigates it, but the backend behavior belongs in sase-core (decisions:rust-core-required), and once Rust fixes it the Python reaper can be removed.

## Lineage

```mermaid
flowchart TD
    n0["sase-228: sase-core spawn_prepared_detached_process leaves runners as direct children of the admission coordinator; double-fork it and drop sase's Python reaper [open]"]
```
