# Bead: sase-152 — chat\_install still starts the AXE orchestrator directly after a chat-driven update, bypassing the service host

[Bead Pages](../README.md) / sase-152

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11y.10.1.3.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-11y.10.1.3.1.land/README.md) · **Size:** small
**Created:** 2026-09-21 02:52:02 EDT · **Closed:** 2026-09-21 06:33:13 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-11y.10.1][1] | The service-host sunset epic whose plan never listed this sixth direct-start path |
| related | [bead:sase-14x][2] | Also about duplicate scheduler instances on athena; different root cause (service run itself is duplicated), but a fix here removes one non-host path that can spawn a scheduler |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-11y/sase-11y.10.1.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14x/README.md

<!-- sase:links:end -->

## Description

Chat-driven updates restart the scheduler through start_axe_daemon instead of the service host's scheduler service proc. See the bug body for the location, reproduction, and fix.

---

\## Bug

- **Location:** `src/sase/integrations/chat_install.py:_ensure_axe_running / _restart_axe (start_axe_daemon)`

Proposed by sase-11y.10.1.3.1.5 (PROPOSED FOLLOW-UP note #2), confirmed by the sase-11y.10.1.3.1 land agent on master b87c8e3ee.

After a chat-driven update, `_update_worker` in `src/sase/integrations/chat_install.py` calls `_ensure_axe_running()` (lines ~193 and ~203). When `is_axe_running()` is false it calls `_restart_axe()` -> `_restart_axe_impl(start=start_axe_daemon, ...)`, which spawns a detached orchestrator directly (`_build_axe_start_command` now execs `sase scheduler run`), outside the SASE service host.

Epic sase-11y.10.1.3.1 made the service host the only CLI path that starts, restarts, or stops the scheduler (ensure watchdog, systemd scope wrapper, update restart, and `sase axe` lifecycle verbs all retired). The service_host_sunset plan never listed this sixth path, so it survived: `start_axe_daemon` / `start_axe_daemon_result` are kept alive only for it. Its user-facing strings still say "axe restart failed" and `_chat_install_worker.py` logs "axe restart succeeded".

Reproduce by reading the code: `git grep -n "_ensure_axe_running\|start_axe_daemon" src/sase/integrations`.


A chat-driven update can start a second scheduler behind the service host's back: the host either races it for the orchestrator lifecycle lock or sees a scheduler it doesn't own. That is the double-supervisor race this epic existed to remove. Fix: route the post-update restart through `restart_after_update()` / `restart_service_proc("scheduler", actor=..., reason="chat update")` from `sase.service.actions` (as `sase update` / `sase flag` / `sase plugin` now do), retitle the messages to "scheduler", then delete `start_axe_daemon`, the `_restart_axe_impl` helper, and whatever of `start_axe_daemon_result` / `_process_start.py` loses its last caller (keep `canonical_axe_start_command`, which `service/executable.py` needs). Related, not a duplicate: sase-14x (39 duplicate `sase service run`/`scheduler run` copies on athena, root cause undiagnosed and predates this path's retarget).

## Notes

[2026-09-21T07:57:00Z · sase-11y.10.1.land] Folded into the remaining-work child epic that the sase-11y.10.1 land agent planned (plan: service_host_sunset_finish, phase chat-restart). The child epic's land agent should close this bead once that phase lands; do not launch it separately.

[2026-09-21T10:33:13Z · sase-11y.10.1.7.land] Fixed by epic sase-11y.10.1.7 phase chat-restart (sase-11y.10.1.7.1, commit 62c902f0d), verified by the sase-11y.10.1.7 land agent: chat_install._update_worker now recovers via _ensure_scheduler_running -> start_service_proc('scheduler', actor='chat-install') plus start_service_host() when the host is down, polling persisted_or_current_status() within the restart_attempts budget. It no longer restarts a scheduler that sase update already restarted. Messages say 'scheduler restart failed' and exit code 5 is kept. start_axe_daemon/start_axe_daemon_result, the _chat_install_worker restart_axe helper, and the orphaned _process_start helpers are deleted; git grep finds no start_axe_daemon, _restart_axe, or _ensure_axe_running in src/tests/tools. canonical_axe_start_command survives for service/executable.py; its now-dead non-canonical branch was collapsed at landing, with its test coverage restored in tests/test_axe_process_start.py.

## Lineage

```mermaid
flowchart TD
    n0["sase-152: chat_install still starts the AXE orchestrator directly after a chat-driven update, bypassing the service host [closed]"]
```
