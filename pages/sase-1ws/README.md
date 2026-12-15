# Bead: sase-1ws — Autonomy decision log files human-launched agents as creator\_role=workflow, so top\_level is never recorded

[Bead Pages](../README.md) / sase-1ws

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1l5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1l5/README.md) · **Size:** medium
**Created:** 2026-12-07 08:50:21 EST

## Description

`_creator_role_for_meta` (src/sase/autonomy/gates.py:123) returns `workflow` whenever the
creator's agent meta has a truthy `workflow_name`. Ordinary human-launched agents also
carry one: the meta for plain agent `10m` (its `10m--gate` meta) has
`workflow_name: "10m"`, `epic_bead_id: None`, `phase_bead_id: None`. So the
`top_level` branch almost never fires, and human-typed agents are logged under the same
role as real workflow workers such as `research.47.linker.w0`.

Evidence on athena, from `~/.sase/autonomy/decisions.jsonl` (780 rows, 2026-10-09 to
2026-12-07): creator_role counts are epic_worker 574, workflow 205, top_level 1 (an
agent named `contract-agent`). The `workflow` rows include plain agents named `0z5`,
`0z7`, `10g`, and `10m`.

Fix direction: decide what separates a top-level, human-launched agent from a workflow
worker. One option is a workflow-specific meta key. Another is treating
`workflow_name == agent name` as top-level. Make the classifier use that signal, and add
a test that covers a plain agent, a workflow agent, and an epic worker.

Found while writing research:202612/auto_directive_status/auto_directive_status.md (the
"Still open" table).

---

\## Bug

- **Location:** `src/sase/autonomy/gates.py:_creator_role_for_meta`

python3 -c "import json,collections as C; print(C.Counter(json.loads(l).get('creator_role') for l in open('/home/bryan/.sase/autonomy/decisions.jsonl')))"  -> {'epic_worker': 574, 'workflow': 205, 'top_level': 1}; the workflow rows include plain human-launched agents (0z5, 10m) whose agent_meta has workflow_name equal to the agent name.

sase autonomy log and any watch metric by creator_role cannot tell your own agents from workflow workers; the roadmap's human-typed vs worker split (E1 watch metrics feeding E3's standard_epics decision) is unmeasurable.

## References

- file:explicit:1594f3a88671be369657be59

## Lineage

```mermaid
flowchart TD
    n0["sase-1ws: Autonomy decision log files human-launched agents as creator_role=workflow, so top_level is never recorded [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Evaluating bug task beads for ranked fix list | 1 |
| read-by | [agent:research.6j.mus][2] | Review task beads for real bugs for epic ranking | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md

<!-- sase:referenced-by:end -->
