# Bead: sase-1ji — Decide whether to add a decisions:update-skew-auto-restart record

[Bead Pages](../README.md) / sase-1ji

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1j6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j6.land.md) · **Size:** small
**Created:** 2026-10-09 23:15:43 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1i1][1] | Same consent question: memory decisions auto-defaulted under %auto need a human path |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1i1/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `decisions/update-skew-auto-restart.md`

If a human approves, add a decisions-web record stating that update-skew recovery relaunches at most once per lineage, only for pre-provider deaths, gated on signature AND witness AND fresh-interpreter probe, out of process via a scheduler job and durable healer proc. Include why the alternatives were rejected (in-runner Popen killed by scope sweep, TUI-driven ,x, unlimited retries), the cost (one ledger plus a job tick every 10 s), and the reopen condition (release pinning, sase-1je, makes Tier 1-2 skew impossible). The epic plan plan:202610/update_skew_agent_auto_restart.md auto-declined this (decision_record=no, decided_by auto).

## Lineage

```mermaid
flowchart TD
    n0["sase-1ji: Decide whether to add a decisions:update-skew-auto-restart record [ready]"]
```
