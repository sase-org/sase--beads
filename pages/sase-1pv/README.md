# Bead: sase-1pv — Let agents hand off a foreground sase tool run check that outlived its expected duration

[Bead Pages](../README.md) / sase-1pv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1nf.14.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nf.14.1.land.md) · **Size:** large
**Created:** 2026-10-29 22:57:29 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-17g][1] | inline-then-escalate design that only escalates when a provider ceiling exists |
| related | [bead:sase-1di][2] | sibling monitor -J join limitation; -f prepared completion with join |
| related | [bead:sase-1pw][3] | Long foreground checks that cannot be handed off make a starved token wait block the agent turn |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17g/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1di/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1pw/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Let an agent hand off a long `sase tool run check` that is already running in the foreground, without rerunning it.

Evidence (proposed by phase sase-1nf.14.1.2, note #1, 2026-10-27): ToolRun
`82acd74f80bfc0ab91b7fc4d8b746743` (`just check`) ran inside a SASE agent with
`SASE_AGENT_NAME`/`SASE_BEAD_ID` set. `sase tool show` records `LAUNCH foreground`,
`CONTEXT provider codex · ceiling — · soft —`, and a 100m 39s duration (it succeeded).
Because the provider exported no `SASE_PROVIDER_SYNC_CEILING_SECONDS`, inline-then-escalate
(sase-1cx / sase-17g) never detached the run. Once it was clearly long (a stale context
baseline 4,719 commits behind selected 933 files), `sase monitor start -J <run>` refused it:
only starter-scoped detached runs can be joined. The only way to hand it off was to cancel
and restart it, which the verification guidance forbids, so the agent's turn stayed blocked
for over 30 minutes.

Possible remediations, for the worker to choose: (a) give agent `sase tool run` a default
sync budget even when the provider has no ceiling, so long checks always escalate into a
joinable detached run; or (b) let `sase monitor start -J` safely adopt a foreground run owned
by the calling agent, with an ownership handoff that survives the turn ending.


Epic sase-1nf.14.1 reduces TUI GC producers and measures acceptance. This is a ToolRun
routing/monitor-join design question in the sase tool control plane that the epic's coder
only ran into while verifying. Changing it needs its own decision about agent sync budgets
or ownership transfer (see decisions record-before-admit / explicit-handoff-fails-closed).

## +1 Evidence

> **+1** by `sase-1ou.6.land--3` · 2026-10-30 07:36:58 EDT
> **Observed since:** 2026-10-30 03:33:08 EDT
>
> Independent completed reproduction in sase-1ou.6.land--3: inline check 327c36b33b7f93515c353a754a7ff9c5 broadened on core-identity-changed and occupied this provider turn for 13,598,804 ms (226m39s), with one pytest worker. No sync ceiling/escalation occurred; joining a foreground run is unsupported. The command was kept running to completion, never canceled or rerun. Final result: 59,102 passed, 17 skipped, 10 pre-existing failures; no_new_failures verdict, exit 1. This is concrete operational impact of the same requested foreground-to-monitor continuation capability.
>
> **References:** file:explicit:bf04ac5b4d503b6fe8c54dbb

## References

- file:explicit:bf04ac5b4d503b6fe8c54dbb

## Lineage

```mermaid
flowchart TD
    n0["sase-1pv: Let agents hand off a foreground sase tool run check that outlived its expected duration [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.6.land--3][1] | Record the completed long inline verification as concrete continuation evidence | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
