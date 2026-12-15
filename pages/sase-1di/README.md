# Bead: sase-1di — Allow sase monitor start -J/--join with -f prepared completion (stage-diagnostics mirroring + join-time fingerprint guard)

[Bead Pages](../README.md) / sase-1di

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1cx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1cx.land/README.md) · **Size:** large
**Created:** 2026-09-30 15:47:43 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1pv][1] | sibling monitor -J join limitation; -f prepared completion with join |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1pv/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Allow `sase monitor start -J/--join RUN` together with `-f/--completion <ref>`, so an escalated verification run can be finished by a prepared-completion monitor instead of only a `-n/--next` follow-up.

Epic sase-1cx (plan:202609/tool_run_escalation.md, phase monitor-join / sase-1cx.5) shipped `-J` and deliberately refuses `-f` with it in v1 (exit 2, pointing at `-n/--next`). Two pieces are needed to lift that refusal safely (from sase-1cx.5 note #1 and the plan's monitor-join step 7):

1. **Stage-diagnostics mirroring.** The hidden `sase tool _join` worker (src/sase/tool/join_worker.py) streams the joined run's output of record and exit into the monitor log, but it does not mirror the run's stage diagnostics into `SASE_MONITOR_DIAGNOSTICS_DIR`. The prepared-completion `pass` gate checks `required_stages` (sase-core `continuation/completion_eval.rs`), so without mirroring a joined run can never satisfy it.
2. **Join-time workspace fingerprint guard.** The frozen verification command in a prepared intent must still describe the run being joined: refuse the join (or the completion) unless the workspace fingerprint at join time equals the run's recorded `fingerprint_before`.

Then drop the `-f` refusal in src/sase/main/monitor/start.py, update `docs/monitors.md` / `docs/tool.md`, and change the `sase_final` skill source note that currently says an escalated check is finished with `-J ... -n`.


Explicitly a non-goal of epic sase-1cx ("`-f` prepared completion with `--join`") and proposed as a PROPOSED FOLLOW-UP by phase sase-1cx.5; it crosses the sase-core completion-evaluation boundary and needs its own design, so it was not folded into the epic's landing.

## Lineage

```mermaid
flowchart TD
    n0["sase-1di: Allow sase monitor start -J/--join with -f prepared completion (stage-diagnostics mirroring + join-time fingerprint guard) [ready]"]
```
