# Bead: sase-17i — Muse remaining async tools (workflow, cron\_\*, subagent\_\*, snooze\_reminder): add a run.toolset allowlist only if telemetry shows wait usage

[Bead Pages](../README.md) / sase-17i

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-177.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-177.land/README.md) · **Size:** medium
**Created:** 2026-09-23 19:22:46 EDT

## Description

Proposed by phase sase-177.4 (epic sase-177; plan "Follow-ups" item 5). After sase-177,
Muse's shell is synchronous, but `muse exec` still exposes other async tools: `workflow`,
`cron_*`, `subagent_*`, and `snooze_reminder`. Any of them could be used to "wait"
across the single turn, which nothing will deliver.

Conditional work: first check telemetry (Muse tool-call records under agent artifacts,
and wait_guard_log.jsonl firings from the new Muse stranded-wait guard) for these tools
being used to wait. Only if they are, add a per-invocation `run.toolset` allowlist to
`muse exec` in MuseProvider.invoke that removes them. If telemetry shows no such use,
close this as not needed with the evidence.

---

\## Feature proposal

Proposed by phase sase-177.4 (epic sase-177; plan "Follow-ups" item 5). After sase-177,
Muse's shell is synchronous, but `muse exec` still exposes other async tools: `workflow`,
`cron_*`, `subagent_*`, and `snooze_reminder`. Any of them could be used to "wait"
across the single turn, which nothing will deliver.

Conditional work: first check telemetry (Muse tool-call records under agent artifacts,
and wait_guard_log.jsonl firings from the new Muse stranded-wait guard) for these tools
being used to wait. Only if they are, add a per-invocation `run.toolset` allowlist to
`muse exec` in MuseProvider.invoke that removes them. If telemetry shows no such use,
close this as not needed with the evidence.


Epic sase-177 shipped the prompt-level and adapter-level fix; the plan explicitly lists this as a post-landing follow-up, not a phase.

## Lineage

```mermaid
flowchart TD
    n0["sase-17i: Muse remaining async tools (workflow, cron_*, subagent_*, snooze_reminder): add a run.toolset allowlist only if telemetry shows wait usage [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-177.land][1] | Verify related links landed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-177.land/README.md

<!-- sase:referenced-by:end -->
