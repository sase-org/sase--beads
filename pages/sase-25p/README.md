# Bead: sase-25p — sase agent readopt passes the caller's PATH to follow-up agents, so one run over plain SSH dies without its provider

[Bead Pages](../README.md) / sase-25p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-25m--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-25m.md) · **Size:** medium
**Created:** 2026-12-27 08:58:59 EST

## Description

`sase agent readopt`, run from a shell with a shorter `PATH` than the original
runner's, starts the monitor and its follow-up agent with that shorter `PATH`.
The follow-up then dies before its first model turn because its provider
command is not found.

Root cause: the runner stamps `SASE_HOST_PATH_SNAPSHOT` into its own
environment, and `_restore_host_path_env` in
`src/sase/agent/_launch_spawn_env.py` puts that value back for the agents it
starts. A detached adoption runs in the caller's process, so there is no
snapshot. The staged handoff's recovery context
(`.sase_handoff_recovery.json`) does not record one either, so
`adopt_monitor_detached_locked` and `deliver_staged_successor_detached` pass on
whatever the caller has.

Seen on apollo on 2026-12-27 while restarting the two agents of sase-25m.
`zsh -lc` there has no nvm directory on `PATH`; `zsh -lic` has. Both monitors
were adopted and ran. Both follow-ups, `bob-cli-181--1` and `bob-cli-189--1`,
failed about a minute later with
`[Errno 2] No such file or directory: 'claude'`.

Suggested fix: keep the origin runner's `PATH` with the staged handoff and
merge it ahead of the caller's, as `_restore_host_path_env` already does for
direct launches. If it cannot be restored, refuse the adoption when the
follow-up's provider command does not resolve, before the one attempt is spent.
The docs now tell people to run the command from a shell that has the provider
on `PATH`.

---

\## Bug

- **Location:** `src/sase/agent/_launch_spawn_env.py:_restore_host_path_env; src/sase/axe/run_agent_exec_staged_recovery_adopt.py:adopt_monitor_detached_locked`

Hold a staged monitor handoff that has a --next action. Run sase agent readopt NAME with a PATH that lacks the provider command, for example ssh host 'zsh -lc "sase agent readopt NAME -j"'. The monitor runs; its follow-up fails with [Errno 2] No such file or directory: 'claude'.

A held handoff that was just rescued stalls again one step later, and the re-adoption itself reports success.

## Lineage

```mermaid
flowchart TD
    n0["sase-25p: sase agent readopt passes the caller's PATH to follow-up agents, so one run over plain SSH dies without its provider [open]"]
```
