# Bead: sase-1tr — Waited-agent output-variable tests lose the producer namespace under the broad lane

[Bead Pages](../README.md) / sase-1tr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tc.3.1.6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tc.3.1.6.land.md) · **Size:** large
**Created:** 2026-11-18 15:40:48 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1oo][1] | Adjacent indexed fixture visibility failure in the broad test lane; shared cause is unproven. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1oo/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1tc.3.1.6.3 note #1; triaged by sase-1tc.3.1.6.land at primary 5b08952c6d. ToolRun 19d8d493aae60d66655ce12bab0d4a87 failed this node in the parallel scoped lane (26 failures, 9289 passed); its one chop SIGTERM notice-count failure was fixed by the epic and is excluded. The proposing phase recorded all other 25 nodes passing serially on clean base 4e5c1b9730 and its unchanged tree. The lander independently reran all 25 nodes together serially at 5b08952c6d: 25 passed in 16.39s. Observed one broad-run failure and passing serial controls; population failure rate and root cause remain unknown. Do not weaken assertions, raise timeouts, or add baseline entries. Investigate reproducible test isolation/index state first. Size large is intentional because the cause is unproven. All-status flake searches, all-type exact-node searches, and both recent-task sweeps found no semantic duplicate for this scope. Active sase-j7/.4 and sase-zu/.3 were reviewed: thematic overlap, but no demonstrated causal mechanism, so neither receives an ownership claim. Adjacent tracking exists in sase-1oo (claim prepass), sase-1pr (unloaded dismissal), sase-1on (group revival), and sase-1sg (TUI full-history row); they are related, not assumed identical. This is unrelated to chop batch recovery code.

Both nodes create the same build-1 producer fixture and call build_agent_output_variable_context with wait_names. It returns {}, causing the unit assertion and then Jinja UndefinedError for agents. One shared context-lookup investigation covers both consumers.

Nodes:
- tests/test_agent_output_variable_context.py::test_waited_agent_variables_load_as_fallback_context
- tests/test_agent_output_variable_workflow_context.py::test_waited_producer_variables_render_in_later_workflow_prompt

---

\## Flake report

- **Test:** `tests/test_agent_output_variable_context.py::test_waited_agent_variables_load_as_fallback_context`
- **Repro:** `sase tool run check`

Proposed by sase-1tc.3.1.6.3 note #1; triaged by sase-1tc.3.1.6.land at primary 5b08952c6d. ToolRun 19d8d493aae60d66655ce12bab0d4a87 failed this node in the parallel scoped lane (26 failures, 9289 passed); its one chop SIGTERM notice-count failure was fixed by the epic and is excluded. The proposing phase recorded all other 25 nodes passing serially on clean base 4e5c1b9730 and its unchanged tree. The lander independently reran all 25 nodes together serially at 5b08952c6d: 25 passed in 16.39s. Observed one broad-run failure and passing serial controls; population failure rate and root cause remain unknown. Do not weaken assertions, raise timeouts, or add baseline entries. Investigate reproducible test isolation/index state first. Size large is intentional because the cause is unproven. All-status flake searches, all-type exact-node searches, and both recent-task sweeps found no semantic duplicate for this scope. Active sase-j7/.4 and sase-zu/.3 were reviewed: thematic overlap, but no demonstrated causal mechanism, so neither receives an ownership claim. Adjacent tracking exists in sase-1oo (claim prepass), sase-1pr (unloaded dismissal), sase-1on (group revival), and sase-1sg (TUI full-history row); they are related, not assumed identical. This is unrelated to chop batch recovery code.

Both nodes create the same build-1 producer fixture and call build_agent_output_variable_context with wait_names. It returns {}, causing the unit assertion and then Jinja UndefinedError for agents. One shared context-lookup investigation covers both consumers.

Nodes:
- tests/test_agent_output_variable_context.py::test_waited_agent_variables_load_as_fallback_context
- tests/test_agent_output_variable_workflow_context.py::test_waited_producer_variables_render_in_later_workflow_prompt

## References

- [bead:sase-1tc.3.1.6.3](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1tc/sase-1tc.3.1.6.3.md)
- file:explicit:daeee05e874919ec98daa999
- file:explicit:4aecc722ba3df33887ba80b0

## Lineage

```mermaid
flowchart TD
    n0["sase-1tr: Waited-agent output-variable tests lose the producer namespace under the broad lane [ready]"]
```
