# Bead: sase-we — Local revival reads ignore the launch-time revival\_inputs archive after chop/cleanup

[Bead Pages](../README.md) / sase-we

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-w2.land` · **Size:** medium
**Created:** 2026-09-04 04:00:34 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-tj][1] | sase-tj is building the queryable agent catalog with revival; its revival surfaces may share or collide with the read paths this task rewires to prefer revival_inputs |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-tj/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-w2.2 (epic sase-w2, prompt-capture-at-launch) as PROPOSED FOLLOW-UP #1; verified still unaddressed by sase-w2.land on 2026-09-04 (no reference to revival_inputs anywhere under src/sase/ace).

Epic sase-w2 made publication prefer the launch-time revival-inputs archive (src/sase/core/revival_inputs.py, captured by src/sase/axe/run_agent_runner_setup.py; preferred by src/sase/agents_sync/inventory_sources.py), but the local revival surfaces still read only the live artifact: the TUI's Agent.get_raw_xprompt_content (src/sase/ace/tui/models/artifact_files.py) and the CLI restart path. After chop/cleanup removes live artifacts, local revival loses the prompt that the archive durably holds, so local revival and publication disagree on the same run.

Remediation: make both read paths prefer ~/.sase/revival_inputs with live-artifact fallback, mirroring inventory_sources.py.

Context: sase-w2.2's PROPOSED FOLLOW-UP #2 (fold the revival_inputs store into the canonical-identity immutable archive that sase-w2.7 added) was declined by sase-w2.land as consolidation with no behavioral gap; revisit only if this task's implementation finds the split store a real obstacle.

---

\## Bug

- **Location:** `src/sase/ace/tui/models/artifact_files.py:get_raw_xprompt_content and the CLI restart read path`

Launch an agent (revival_inputs captured at preprocess), chop/cleanup its live artifacts, then revive from the ACE TUI or restart via CLI: prompt content is missing even though ~/.sase/revival_inputs holds raw_xprompt.md; publication via src/sase/agents_sync/inventory_sources.py finds it fine

Post-chop local revival/restart silently loses the prompt sase-w2.2 captured, so local revival and dismissed publication disagree about the same run

## Lineage

```mermaid
flowchart TD
    n0["sase-we: Local revival reads ignore the launch-time revival_inputs archive after chop/cleanup [closed]"]
```
