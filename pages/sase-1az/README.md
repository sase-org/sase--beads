# Bead: sase-1az — sase-core agent index open crashes instead of migrating when the DB schema\_version stamp is ahead of the code version

[Bead Pages](../README.md) / sase-1az

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1aq.10.7.5.7.land` · **Size:** medium
**Created:** 2026-09-27 05:01:45 EDT

## Description

Proposed by phase sase-1aq.10.7.5.7.2 (matched_deploy, PROPOSED FOLLOW-UP #2) and routed by the sase-1aq.10.7.5.7 land agent.

1. On Athena (2026-09-27 ~06:50Z) the agent artifact index sqlite had its meta `schema_version` stamped 34 by some unreleased/workspace sase-core build; no released commit defines v34.
2. After `sase update` installed sase-core b57cd21 (code schema v33), `sase agent index status|verify|gc|rebuild` all crashed instead of migrating: because the stamped version was ahead of the code version, the open path skipped the v31 ensure-column step for `gate_shell_id`, then the unconditional `CREATE INDEX idx_agent_artifacts_gate_shell_id` batch failed with `no such column: gate_shell_id`.
3. The phase repaired Athena by resetting the stamp and replaying gc (sqlite backup `~/.sase/agent_artifact_index.sqlite.pre-matched-deploy-20260927T064040Z.bak` on Athena).

Suggested fix: make the index-creation batch ensure its columns unconditionally (idempotent ensure-column before CREATE INDEX), or have open handle a version-ahead stamp (treat as needing re-ensure / rebuild rather than skipping migrations). Add a regression that opens a DB stamped version+1 lacking the column.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/agent_scan/index/storage.rs (index open / schema migration; CREATE INDEX idx_agent_artifacts_gate_shell_id)`

Stamp an agent artifact index DB's meta schema_version to code_version+1 on a DB lacking gate_shell_id, then run sase agent index status: it fails 'no such column: gate_shell_id' instead of migrating.

Any host that ever ran a newer workspace build of sase-core bricks sase agent index status/verify/gc/rebuild after moving back to a released build; needs manual sqlite repair.

## Lineage

```mermaid
flowchart TD
    n0["sase-1az: sase-core agent index open crashes instead of migrating when the DB schema_version stamp is ahead of the code version [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.m.final][1] | Check if catalog schema-skew is the same root cause as the index schema_version-ahead crash | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.m.final/README.md

<!-- sase:referenced-by:end -->
