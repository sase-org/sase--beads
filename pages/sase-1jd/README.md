# Bead: sase-1jd — CI import-recording test: forbid post-provider first imports and enforce preload\_post\_gate\_modules

[Bead Pages](../README.md) / sase-1jd

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1j6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j6.land.md) · **Size:** large
**Created:** 2026-10-09 23:15:01 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1r4][1] | Preloading the staged-adoption modules (sase-1jd) would prevent the lazy import that tore; this bead covers classification and the zombie monitor |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1r4/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Add a CI test that records every module a runner imports during a representative run and fails if any sase module is first imported after the provider turn starts, turning preload_post_gate_modules into a test-enforced invariant (proposed by sase-1j6.9, epic sase-1j6).

Epic sase-1j6 recovers update-skew deaths after the fact and only relaunches pre-provider deaths; preventing post-provider first imports is a separate prevention effort the plan explicitly deferred as follow-up P1.

## +1 Evidence

> **+1** by `17s` · 2026-11-03 17:35:19 EST
> **Observed since:** 2026-11-03 17:04:41 EST
>
> Live incident 2026-11-03 10:56: sase update ff a1a07efff8->ced5901dd5 while 3 runners were mid-run. Each died at a post-provider first import: run_agent_exec_staged_adopters._adopt_monitor's function-level 'from sase.axe.run_agent_exec_monitor import capture_monitor_handoff' (old caller passed require_capture=True, new callee dropped it), and the same for handle_gate_marker(persist_chat). Neither sase.axe.run_agent_exec_* nor sase.monitor.start_stage* is in preload_post_gate_modules. Victims: sase-1n6.11.1, 178.w0--plan, 17a--3. Full analysis is in the referenced report; follow-up classification bug is sase-1r4.
>
> **References:** file:explicit:f74a4a55895bd4bf85391571

## References

- file:explicit:f74a4a55895bd4bf85391571

## Lineage

```mermaid
flowchart TD
    n0["sase-1jd: CI import-recording test: forbid post-provider first imports and enforce preload_post_gate_modules [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:17s][1] | Determine whether existing update-skew follow-ups already cover the TypeError signature-skew gap | 1 |
| read-by | [agent:research.3a.grk][2] | Need CI-green phase closeout plus remaining high-impact candidates and install-canary drafts to judge conflict and priority | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.17s/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md

<!-- sase:referenced-by:end -->
