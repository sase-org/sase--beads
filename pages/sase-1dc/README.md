# Bead: sase-1dc — Retire tool\_run\_escalation

[Bead Pages](../README.md) / sase-1dc

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `tool_run_escalation`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1cx.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1cx.3.md) · **Size:** small
**Created:** 2026-09-30 08:36:38 EDT · **Closed:** 2026-09-30 14:27:13 EDT

## Flag

- **Key:** `tool_run_escalation`
- **Remove by date:** `2026-12-29`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

An agent's `sase tool run` under a provider ceiling starts the run detached, waits within the ceiling budget, and escalates to `sase monitor start -J` instead of being killed; `--detach`, `-J/--join`, and ceiling-bounded `sase tool wait`/`show -F` are available.

---

\## Feature flag `tool_run_escalation` · beta

- **On:** An agent's `sase tool run` under a provider ceiling starts the run detached, waits within the ceiling budget, and escalates to `sase monitor start -J` instead of being killed; `--detach`, `-J/--join`, and ceiling-bounded `sase tool wait`/`show -F` are available.
- **Off:** Agent `sase tool run` stays a plain inline run, `--detach` and `-J/--join` are refused as not enabled, and `sase tool wait`/`show -F` ignore the provider ceiling.

**Remove when:** The sase-17g epic's final phase lands; it deletes the Off branch and closes this bead.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-30T18:27:13Z · sase-1cx.7] Removed tool_run_escalation in phase sase-1cx.7: deleted all Off branches (detach -d gate, sync_wait_budget gate, inline-escalation gate, monitor -J gate), removed the registry entry and schema block, deleted flag-off tests and harness flag matrix; On behavior is now unconditional.

## Lineage

```mermaid
flowchart TD
    n0["sase-1dc: Retire tool_run_escalation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1cx.7][1] | flag bead for tool_run_escalation removal in phase 7 | 1 |
| read-by | [agent:sase-1d5.8--1][2] | diagnose flag lint failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1cx.7/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1d5.8.md

<!-- sase:referenced-by:end -->
