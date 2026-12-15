# Bead: sase-1pq — test\_multiple\_groups\_expand\_primary\_and\_switch\_one\_at\_a\_time times out mounting its screen in the broad lane

[Bead Pages](../README.md) / sase-1pq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1pn.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pn.land.md) · **Size:** large
**Created:** 2026-10-29 16:22:09 EDT

## Description

Proposed by sase-1pn.3 note #3. ToolRun 15740c604fa23ba51d679d4c7b5472cb failed once at pilot.pause after push_screen, test_custom_gate_modal.py:188, with WaitForScreenTimeout; call duration was 74.37 seconds. The phase reports serial passes on clean base and unchanged worktree; lander independently passed the node in 0.12 seconds at 7e562f58f8. Population failure rate unknown. No proven root cause or causal active epic; topical overlap with gate work is insufficient. Search across all task statuses and past-week sweep found no duplicate. Investigate screen lifecycle/scheduling under the broad lane, preserving the assertions and without just raising timeouts. Size large because the cause is unknown.

---

\## Flake report

- **Test:** `tests/ace/tui/test_custom_gate_modal.py::test_multiple_groups_expand_primary_and_switch_one_at_a_time`
- **Repro:** `sase tool run check; serial control: .venv/bin/python -m pytest -q tests/ace/tui/test_custom_gate_modal.py::test_multiple_groups_expand_primary_and_switch_one_at_a_time`

Proposed by sase-1pn.3 note #3. ToolRun 15740c604fa23ba51d679d4c7b5472cb failed once at pilot.pause after push_screen, test_custom_gate_modal.py:188, with WaitForScreenTimeout; call duration was 74.37 seconds. The phase reports serial passes on clean base and unchanged worktree; lander independently passed the node in 0.12 seconds at 7e562f58f8. Population failure rate unknown. No proven root cause or causal active epic; topical overlap with gate work is insufficient. Search across all task statuses and past-week sweep found no duplicate. Investigate screen lifecycle/scheduling under the broad lane, preserving the assertions and without just raising timeouts. Size large because the cause is unknown.

## References

- file:explicit:fa4e166bf4135802647a61a0

## Lineage

```mermaid
flowchart TD
    n0["sase-1pq: test_multiple_groups_expand_primary_and_switch_one_at_a_time times out mounting its screen in the broad lane [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:toobig-91.test_stale_running_cleanup.0][1] | Check whether WaitForScreenTimeout flake bead names a shared root cause that covers AcePage startup | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-91.test_stale_running_cleanup.0/README.md

<!-- sase:referenced-by:end -->
