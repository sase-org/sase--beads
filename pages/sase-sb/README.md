# Bead: sase-sb — Agents that poll a background just test-scoped skip /sase\_final and force declaration recovery

[Bead Pages](../README.md) / sase-sb

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0bq](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0bq.md) · **Size:** large
**Created:** 2026-08-23 10:54:21 EDT · **Closed:** 2026-09-18 12:14:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-s9][1] | Discovered when sase-s9.2 skipped /sase_final and entered a poll/wait loop |
| related | [bead:sase-sc][2] | Same context-free provider invoke as the declaration-recovery path this tale fixed |
| related | [bead:sase-sd][3] | A refuse is still always terminal even after recovery evidence lands |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-s9/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sc/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sd/README.md

<!-- sase:links:end -->

## Description

\## Bug

Agent `sase-s9.2` (run `20260823120149`) implemented its phase in full, then never
called `/sase_final`. It entered a poll/wait loop on a background `just test-scoped`
monitor and returned. Six consecutive "I'll wait for the background task" replies
appear in its `live_reply.md`. That skip is what made declaration-recovery necessary;
the recovery turn then refused the commit (fixed by this tale). The trigger remains:
agents that poll a background command instead of handing off through `/sase_monitor`
still skip the declaration and strand a held workspace.

Artifacts: `~/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202608/23/20260823120149/`.

This is not caused by epic sase-s9 (procs tab query filtering); it is a general
declaration-path failure mode discovered while that epic's phase ran.

---

\## Bug

- **Location:** `agent runner /sase_final skill; sase-s9.2 run 20260823120149 live_reply.md`

Agent starts a background just test-scoped, then replies repeatedly with 'I'll wait for the background task' instead of /sase_monitor; the turn ends without /sase_final. See artifacts ace-run/202608/23/20260823120149/.

Required declaration is missing; recovery may refuse; the workspace is held and the phase implementation can be reset.

## References

- [plan:202608/finalizer\_recovery\_evidence.md](https://github.com/sase-org/sase--plans/blob/main/202608/finalizer_recovery_evidence.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-sb: Agents that poll a background just test-scoped skip /sase_final and force declaration recovery [closed]"]
```
