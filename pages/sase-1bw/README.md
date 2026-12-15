# Bead: sase-1bw — Launch-scratch liveness fails closed on post-birth SSH sessions, so the dead-launch backstop reclaims nothing on SSH-reached hosts

[Bead Pages](../README.md) / sase-1bw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1bf.land` · **Size:** large
**Created:** 2026-09-27 21:17:49 EDT · **Closed:** 2026-11-17 11:04:29 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1bf][1] | Parent epic whose scratch-liveness phase (sase-1bf.2) introduced the fail-closed rule for unreadable post-birth processes; its landing tale adds the zombie exemption. |
| related | [bead:sase-1ne][2] | Same reaper, different blocker: sase-1bw keeps the dead-launch pass from reclaiming (liveness incomplete); this bead keeps the ordinary age pass from reclaiming (remove_dir_all fails) |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1bf/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ne/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `sase-core crates/sase_core/src/launch_scratch_liveness.rs (observe_unreadable / is_pre_launch fail-closed rule for unreadable post-birth processes)
`

Proposed by phase bead sase-1bf.6 (host-acceptance, PROPOSED FOLLOW-UP note #3) and triaged by the sase-1bf land agent.

On a Linux host that runs agents, open an SSH session to the host *after* a launch-keyed scratch entry (`$SASE_TMPDIR/cargo-targets/<key>` or `agent-tmp/<key>`) was created, let that launch exit (or SIGKILL it so runner-exit cleanup never ran), wait past `managed_tmp.dead_launch.grace_seconds`, and run the housekeeping `managed_tmp_reap` pass (or call `observe_launch_scratch_liveness` over the entry). The user-owned `sshd` session process is non-dumpable, so `/proc/<pid>/environ` and `/proc/<pid>/cwd` fail with EACCES for the same uid. It started after the candidate's birth time, so the sase-1bf.2 pre-launch exemption does not apply. `observe_unreadable` then marks every older candidate `complete=false`, and the dead-launch pass counts it in `dead_launch_preserved_incomplete` instead of removing it. The same rule makes runner-exit cleanup (`launch_scratch_cleanup`) skip with "liveness was incomplete" whenever an SSH login started during the agent's run and is still open at exit.

Observed during sase-1bf.6 acceptance on 2026-09-27 on apollo and athena: every production entry was preserved (explained-zero `dead_launch_removed`). Only synthetic dead keys created after the acceptance SSH session was opened were removed (`dead_launch_removed=2`). The acceptance agent's own SSH session was post-birth for every older entry.

A stale TUI's zombie children (also noted in sase-1bf.6 #3) are handled separately by the sase-1bf landing tale. This bead covers live, non-dumpable, same-uid processes that cannot have inherited the scratch environment: sshd session children, and possibly systemd --user/sd-pam restarts or tailscale SSH children. A safe rule needs design work. One candidate: a non-dumpable process whose parent chain reaches a different-uid (root) process before any same-uid ancestor cannot have inherited the launch env, because env flows parent to child only and a root parent cannot descend from the user's agent without a setuid step. Before deciding, think about sudo/setuid edge cases, including `sase sudo` and `sase_sudo_runner`.


The sase-1bf dead-launch backstop and runner-exit cleanup silently degrade to the age-horizon fallback (`managed_tmp.horizons.build_scratch_seconds`, 1 day) on any host where the user keeps an SSH session open. apollo and athena are both reached over SSH, and their cargo-targets buckets still held 34 GiB and 70 GiB after acceptance. The refusals are visible (`dead_launch_preserved_incomplete`, runner-log `launch_scratch_cleanup` skip reasons), but not reclaimed.

## Notes

[2026-10-20T19:07:05Z · sase-1nf.2] Binding evidence from reap-sase: sase tool run test 23c5a914440c3cbc083925a2cde40076 passed (25 tests), including fake sshd-like /system.slice ancestry producing complete liveness with exempted_system_service=1, orphan unreadable ancestry remaining incomplete, and cleanup_launch_scratch_key removing the service-session candidate. The core phase sase-1nf.1 check 9ec26ebae270dea7b7dbf5d28f0e47bf passed. Production reclaim acceptance remains for the epic land agent.

[2026-11-17T16:04:29Z · 1dg] Backlog triage: fixed by sase-core 6f354df4 (2026-10-20, sase-1nf.1) "fix(managed-tmp): repair 0555 trees and exempt system-service sessions" (in the current pin); athena managed_tmp_reap runs now report dead_launch_removed > 0.

## +1 Evidence

> **+1** by `9b` · 2026-10-20 12:28:24 EDT
> **Observed since:** 2026-10-20 12:01:55 EDT
>
> Still live on apollo 2026-10-20 at sase 2648c7cdd and core b664b15b, after the sase-1n8 ENOSPC fixes. sase disk reap -j (dry run) preserved 267 dead-launch entries and 17 pressure candidates because 'liveness was incomplete'. The blocking processes are same-uid and non-dumpable: sshd pid 3465998 (started 13:27 UTC), gpg-agent, ssh-agent, sd-pam, npm root, and python3. New impact: the same rule defeats sase-1n8.4. Monitor-settlement reclaim skipped starter target gh_sase-org__sase-ws10-261020_091901 (created 13:19 UTC) with '3465998: environ unreadable', while targets created after 13:27 UTC were removed. It also defeats sase-1n8.5, because the emergency age only applies to complete observations. Apollo had 18 GB free and 25 GB in cargo-targets. Details: research:202610/athena_apollo_audit_triage.md.
>
> **References:** file:explicit:56d4cfee82043e7780893450

## References

- file:explicit:56d4cfee82043e7780893450

## Lineage

```mermaid
flowchart TD
    n0["sase-1bw: Launch-scratch liveness fails closed on post-birth SSH sessions, so the dead-launch backstop reclaims nothing on SSH-reached hosts [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:9b][1] | Check whether the reaper liveness-incomplete and cargo-target retention issues found while triaging the athena/apollo audit are already tracked | 1 |
| read-by | [agent:research.3a.grk][2] | Need CI-green phase closeout plus remaining high-impact candidates and install-canary drafts to judge conflict and priority | 1 |
| read-by | [agent:sase-1nf.2][3] | Need the tracked production acceptance before recording this phase's core test evidence | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.9b/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.2/README.md

<!-- sase:referenced-by:end -->
