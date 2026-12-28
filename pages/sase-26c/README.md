# Bead: sase-26c — A macro that wraps a swarm without a --- line silently launches one agent

[Bead Pages](../README.md) / sase-26c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-26b](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-26b/README.md) · **Size:** medium
**Created:** 2026-12-27 20:45:56 EST

## Description

A macro that wraps a swarm macro launches one agent instead of the swarm, and nothing warns about it. Adding a `---` line at the end of the wrapper's body makes it work, but no error or doc says so.

Root cause: `_expand_macro_swarms_with_metadata` expands only references whose own body has a `---` line (`swarm_names`). A wrapper without one passes through as an ordinary segment. Its body is expanded later by `process_macro_references`, which keeps only the swarm's first segment.

Possible fixes: treat a macro whose body calls a swarm as a swarm, or refuse the launch and name the `---` fix. Also document the working form in `docs/reference/macros/multi-agent-prompts.md`.

Related: sase-245 is the same gap in the separate `sase` block analyzer.

---

\## Bug

- **Location:** `src/sase/agent/macro_swarm.py (_expand_macro_swarms_with_metadata, swarm_names)`

Define a macro `wrap` with a `prompt: text` input and the body `#research_swarm(plan=true):: {{ prompt }}`. On sase 670db69ab5, call `expand_prompt_for_typed_launch("+sase #wrap:: hello")`. It returns one unit, `%id(cdx, clan={@1})`, which tells the agent it is one of several researchers. Add a final `---` line to the body and the same call returns every swarm member. Nothing was launched for this check.


Anyone who wraps a swarm in their own macro gets one agent briefed as a member of a swarm that never starts, so the research, report and plan never happen.

## References

- [research:202612/research\_and\_plan\_wrapper\_macro.md](https://github.com/sase-org/sase--research/blob/HEAD/202612/research_and_plan_wrapper_macro.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-26c: A macro that wraps a swarm without a --- line silently launches one agent [open]"]
```
