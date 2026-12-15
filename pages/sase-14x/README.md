# Bead: sase-14x — Athena runs 39 duplicate copies of sase service/scheduler and every axe routine, saturating the host at load 70

[Bead Pages](../README.md) / sase-14x

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.kellys_mbp.research.c.final` · **Size:** large
**Created:** 2026-09-20 21:40:18 EDT · **Closed:** 2026-10-26 13:48:20 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-152][1] | Also about duplicate scheduler instances on athena; different root cause (service run itself is duplicated), but a fix here removes one non-host path that can spawn a scheduler |
| related | [bead:sase-15q][2] | Also a sase.service/host process-environment defect on a host; fix may touch service env capture |
| related | [bead:sase-1bm][3] | Host saturation at load 16-22 is why no quiet-host D10 sample exists |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-152/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15q/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1bm/README.md

<!-- sase:links:end -->

## Description

Found on athena on 2026-09-20 while researching an unrelated Agents-tab selection-jump
bug. The machine is running 39 near-identical copies of every SASE daemon, saturating a
64-core box.

Observed process counts (`ps -eo cmd | grep -oE 'sase (service run|scheduler run|axe routine run [a-z_]+)' | sort | uniq -c`):

    39  sase service run
    39  sase scheduler run
    39  sase axe routine run waits
    39  sase axe routine run housekeeping
    39  sase axe routine run hooks
    39  sase axe routine run external_mirror
    39  sase axe routine run comments
    39  sase axe routine run checks
     1  sase axe routine run telegram

38 of each `service run` / `scheduler run` share a byte-identical command line
(`/home/bryan/.local/bin/sase ...`); the remaining one is the uv-tool shim path
(`.../uv/tools/sase/bin/sase ...`). That is ~270 redundant processes. Start times
cluster within tens of minutes of each other, so this is an ongoing respawn loop rather
than a one-time pile-up left over from a crash.

Resulting machine state:

    load average: 70.83, 64.20, 68.58   (64 cores - saturated)
    Mem: 62 GB total, 51 GB used, 11 GB available

Root cause is NOT diagnosed. Two unverified leads worth starting from: (a) whoever owns
service/scheduler ownership handover is not detecting an already-running instance before
spawning (see the related `Retire service_host` task); (b) `sase tui --restart-service`
is in the running TUI's command line on this host, so a restart path that spawns without
reaping is a candidate.

Independent impact beyond the raw load: 39 competing schedulers write agent state
concurrently, which produces continuous Agents-roster churn, and a saturated box
stretches the TUI's async refresh apply window from milliseconds into seconds. Both
materially amplify the selection-jump defect documented in the research report
referenced on this bead, though that bug reproduces independently of this one.

---

\## Bug

- **Location:** `athena host processes: sase service run, sase scheduler run, sase axe routine run <name>`

\## Reproduce

On athena (or any host showing the symptom):

    ssh athena "ps -eo cmd | grep -oE 'sase (service run|scheduler run|axe routine run [a-z_]+)' | sort | uniq -c | sort -rn"
    ssh athena "uptime; free -g | head -2"
    # start-time clustering (confirms respawn loop vs. one-time pile-up):
    ssh athena "ps -eo etimes,lstart,cmd | grep 'sase service run' | grep -v grep | sort -n | head"

Expect one `service run` and one `scheduler run`; observed 39 of each.


\## Impact

Athena is the always-on fleet hub, so this degrades every agent run on it: load average
70 on 64 cores with 11 GB RAM free leaves no headroom, and ~270 redundant processes
compete to write the same SASE state. It also amplifies the Agents-tab selection-jump
bug (roster churn plus multi-second refresh windows). Severity is operational rather
than correctness: nothing is known to be corrupted, but the host is one workload away
from thrashing.

## Notes

[2026-10-26T17:48:20Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. The symptom is gone: `ps` on athena today shows exactly one `sase service run`, one `sase scheduler run` and one of each axe routine (load ~13-15). Shortly after filing, 562d52db04 (2026-09-21) made the service host refuse detached spawns under pytest (control.start_service_host and run_service_host exit 125), the likeliest source of 38 identical ~/.local/bin/sase copies, and 501310b755 fixed the service-host startup lock race.

## Lineage

```mermaid
flowchart TD
    n0["sase-14x: Athena runs 39 duplicate copies of sase service/scheduler and every axe routine, saturating the host at load 70 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.27.final][1] | Check whether duplicate-host bead overlaps service research findings (M8/M9, orphan children) | 1 |
| read-by | [agent:research.40.cld][2] | Research multi-machine/duplicate scheduler implications for service proc migration evaluation | 2 |
| read-by | [agent:research.40.final][3] | Check bead cited by research.40.cld as prior design context for jobs vs service procs | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.27.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.40.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.40.final/README.md

<!-- sase:referenced-by:end -->
