# Bead: sase-1oc — Declined auto question gates persist an outcome=auto policy block and decision-log row while parked for a human

[Bead Pages](../README.md) / sase-1oc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1o5.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1o5.land/README.md) · **Size:** large
**Created:** 2026-10-25 00:50:44 EDT

## Description

Proposed by phase sase-1o5.1 (epic sase-1o5, PROPOSED FOLLOW-UP note #2); triaged and
independently reproduced by the sase-1o5 land agent at master 113d799b2c.

Background: sase-1o5.1 made option-less question rounds park for a human under an auto
question policy instead of crashing auto-resolution. `GateAdapter.decline_auto_execution`
(src/sase/notification_gates/adapter.py) is consulted by `should_auto_execute`
(src/sase/notification_gates/service_evaluation.py) on both the live and journal-resume
creation paths. The epic plan required that "the parked gate's persisted policy block and
journal must not claim an automatic outcome that never happened", and said to record a
follow-up rather than invent fields if the block schema could not express it. It cannot.

Root cause: `effective_auto_state` calls `_evaluate_gate_request` first, which runs core
`evaluate()`, appends the decision-log row, and builds `policy_block_for_decision(decision)`
with `outcome: "auto"`. Only afterwards does `should_auto_execute` consult the adapter
decline. The declined gate is normalized to manual (`auto.enabled=false`,
`auto_resolution.state="disabled"`) but keeps the untouched block and log row.

Observed (throwaway probe built on the tests/test_user_question_gates.py fixtures with an
explicit `question_fixture` policy): the parked gate's request.json `auto` envelope is
`{"enabled": false, "policy": {"outcome": "auto", "value": "first", "rule":
"gates.question", "profile": "question_fixture", ...}}`, and `gate.auto_resolution` is
`state=disabled` with the same `outcome: auto` block.

Remediation needs a schema decision, likely in sase-core's gate decision/policy block
wire: express "declined: needs human" (a distinct outcome or a decline reason), then have
the Python seam record it in the block and decision log. Until then, provenance readers
(for example the sase-1o5 question-round projection, which classifies actors from
response `source`/`caller` and uses request `auto.policy` only when the actor is
`auto_policy`) must never trust the block's `outcome` alone.

---

\## Bug

- **Location:** `src/sase/notification_gates/service_evaluation.py:effective_auto_state (block built before should_auto_execute decline)`

With an explicit auto question policy (tests.autonomy_contract.harness
`question_first_fixture_record`, as in `test_option_less_auto_question_parks_for_human`),
create a question gate whose round contains an option-less question with `auto=True`.
The gate parks for a human (notification published, auto_resolution.state=disabled), but
its request.json `auto.policy` block and the decision-log row still record
`outcome: "auto"`, `value: "first"`.


Audit trails and decision logs claim a first-option automatic answer for gates a human actually had to answer; any reader trusting the block outcome misattributes provenance.

## Lineage

```mermaid
flowchart TD
    n0["sase-1oc: Declined auto question gates persist an outcome=auto policy block and decision-log row while parked for a human [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Evaluating bug task beads for ranked fix list | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md

<!-- sase:referenced-by:end -->
