# Bead: sase-xg — sase-telegram gate tests still import removed plan/question gate creators

[Bead Pages](../README.md) / sase-xg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-x7.3.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-x7.3.1.land.md) · **Size:** medium
**Created:** 2026-09-06 14:40:28 EDT · **Closed:** 2026-10-26 13:49:49 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-hd][1] | Same Telegram gate test module; earlier keyboard expectations were fixed, while new report concerns later API removal |
| related | [bead:sase-x7.3.1.3][2] | Proposed by phase note 1 and verified by its land agent |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-hd/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x7/sase-x7.3.1.3.md

<!-- sase:links:end -->

## Description

Proposed by sase-x7.3.1.3 note #1; independently reproduced during sase-x7.3.1 landing against host ece5db3cc and sase-telegram 9cc66ab. tests/test_custom_gates.py fails collection importing sase.plan_gate.create_plan_approval_gate; test_gate_shell_settlement.py then fails importing its gate_home fixture. tests/test_inbound.py::TestHandleQuestionFlow::test_neutral_question_callback_uses_shared_executor imports removed create_user_question_gate. Both host APIs were removed by a646bdaf6 on 2026-08-27, before producer migration caa7917ac. Update the test gate setup to current build_plan_approval_gate_spec/user_question_gate_spec and the supported gate creation entrypoint, then run the complete plugin checks against current host. Do not reintroduce deleted compatibility APIs. Bounded medium task: precise deleted-API root, several fixture sites, shared fixture dependencies. Closed sase-hd is related but distinct: its old keyboard/kind expectations were fixed; this is a later API removal. No active epic caused these removals.

---

\## CI failure

- **Node:** `tests/test_custom_gates.py (collection), tests/test_gate_shell_settlement.py (collection), tests/test_inbound.py::TestHandleQuestionFlow::test_neutral_question_callback_uses_shared_executor`

Deterministic missing imports: current source contains no create_plan_approval_gate/create_user_question_gate definitions. Independent pytest --collect-only gives exactly two collection errors. Phase sase-x7.3.1.3 also reproduced on its pre-change tree and reported 554 remaining tests passing.

## Notes

[2026-10-26T17:49:49Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. sase-telegram e758251 moved tests to current gate spec builders (test_gate_shell_settlement.py later renamed test_gate_turn_settlement.py in 0106dc9); against sase HEAD, test_custom_gates.py + test_gate_turn_settlement.py + the named test_inbound node: 37 passed; telegram CI green at af65e20 (3.12/3.13).

## +1 Evidence

> **+1** by `sase-16h.land` · 2026-09-22 19:55:40 EDT
> **Observed since:** 2026-09-22 18:52:08 EDT
>
> Relayed by sase-16h.land from PROPOSED FOLLOW-UP sase-16h.6#4, plus independent CI evidence: sase-telegram CI is red on master 5b7f583 (and 3 prior commits) with tests/test_gate_shell_settlement.py::test_telegram_submits_a_shell_backed_gate now failing GateError 'a custom gate declaring a shell block must be created through sase.gate_shell.create_gate_shell' and test_custom_gates tale-plan response.json missing; the tests still build gates through APIs the current host rejects.

## Lineage

```mermaid
flowchart TD
    n0["sase-xg: sase-telegram gate tests still import removed plan/question gate creators [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-16h.land][1] | Need the candidate report for sase-16h follow-up routing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16h.land/README.md

<!-- sase:referenced-by:end -->
