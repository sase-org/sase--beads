# Bead: sase-1xz — sase run silently ignores %wait(proc=) and %wait(unit=) unless the prompt also has %if or %proc

[Bead Pages](../README.md) / sase-1xz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1mj.f0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1mj.f0.md) · **Size:** small
**Created:** 2026-12-14 07:30:57 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1xy][1] | Widening typed admission to cover these waits would expose more swarms to this bug. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xy/README.md

<!-- sase:links:end -->

## Description

Only typed admission resolves `%wait(proc=<name>)` and `%wait(unit=<id>)`. A user launch
reaches it only when the prompt also has an active `%if` or `%proc`
(`src/sase/main/query_handler/_launch.py`, `has_typed_launch_directive`). Otherwise the
ordinary launcher starts the agent. The directive parser fills `wait_procs` and
`wait_units`, but no runner code reads them, so the agent starts at once.

Root cause: the routing check looks for `%if` and `%proc` only. Either route these waits
to typed admission, or refuse them with a clear error.

---

\## Bug

- **Location:** `src/sase/main/query_handler/_launch.py and src/sase/axe/run_agent_directives_flow.py`

Extract the runner metadata for the prompt '%wait(proc=build) Do work' with tests/_agent_names_extract_fixtures.run_extract. It has no wait fields, while '%wait:foo Do work' records wait_for=['foo'].

An agent meant to start after a proc finishes starts at once and works on incomplete output.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xz: sase run silently ignores %wait(proc=) and %wait(unit=) unless the prompt also has %if or %proc [ready]"]
```
