# Bead: sase-1k5 — test\_facade\_rehydrates\_valid\_tale\_and\_ordered\_schema fails against sase-core 87ae2809: tale schema gained decisions.\<id\>.corrects

[Bead Pages](../README.md) / sase-1k5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jy.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md) · **Size:** small
**Created:** 2026-10-11 19:12:00 EDT · **Closed:** 2026-10-11 19:17:18 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1pe][1] | Closed owner of the plan-validate facade node; its 2026-10-17 dirty-tree failure postdates that close |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1pe/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1jy.6 (note #1) while implementing epic sase-1jy; triaged and filed by the sase-1jy land agent.

`tests/test_plan_validate.py::test_facade_rehydrates_valid_tale_and_ordered_schema` fails deterministically in agent workspaces on master d289b664a6. `plan_frontmatter_schema("tale")` now returns `decisions.<id>.corrects` between `decisions.<id>.requested` and `decisions.<id>.answer`, but the test's expected field list does not include it. (pytest's positional diff also reports an extra `bead_id`; that is only the one-slot shift.)

Root cause: sase-core 87ae2809 ("feat(plan)!: allow memory decisions to default true via corrects quotes", 2026-10-11, agent 0zq, no bead) added `corrects` to the decision grammar, plus `correction` / `claim_not_found` provenances. It is marked BREAKING: older sase-core readers reject the new provenance strings on frozen plan-decision payloads. The workspace `.venv` builds `sase_core_rs` from the linked sase-core checkout, which already contains 87ae2809. sase's `sase-core-revision.txt` pin (792255d5) predates it, so CI built at the pin still passes, but the test will go red as soon as the pin moves. No sase-side code references `corrects` yet.

Fix: when moving the sase-core pin past 87ae2809, update the expected schema list in this test. Then check whether any sase Python surface (plan validate/render, decision sheets, TUI and Telegram decision UIs) needs to accept or render `corrects` and the new provenances.

---

\## CI failure

- **Node:** `tests/test_plan_validate.py::test_facade_rehydrates_valid_tale_and_ordered_schema`

Fails in isolation on every run with the workspace sase_core_rs built from linked sase-core at or after 87ae2809, and on the clean base sase-1jy.6 stashed back to; the expected list simply lacks the new decisions.<id>.corrects field.

## Notes

[2026-10-11T23:17:18Z · sase-1jy.land] Already fixed upstream: 117f4cebbc (agent 0zq, landed on origin/master minutes before this bead was filed) adds decisions.<id>.corrects to the expected schema in tests/test_plan_validate.py and moves sase-core-revision.txt past 87ae2809. Verified: the node passes on master 117f4cebbc.

## Lineage

```mermaid
flowchart TD
    n0["sase-1k5: test_facade_rehydrates_valid_tale_and_ordered_schema fails against sase-core 87ae2809: tale schema gained decisions.&lt;id&gt;.corrects [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jy.land][1] | Confirm status and links after filing follow-up | 1 |
| read-by | [agent:sase-1ou.1][2] | find fix commit for fixed-at | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md

<!-- sase:referenced-by:end -->
