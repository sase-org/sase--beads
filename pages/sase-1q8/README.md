# Bead: sase-1q8 — Unowned full-lane flakes seen during sase-1q5 phases: fakey gate-capacity join timeout, node-jump page query clear-retry, prompt-bar hot-spare reveal

[Bead Pages](../README.md) / sase-1q8

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1q5.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q5.land.md) · **Size:** large
**Created:** 2026-10-31 00:32:21 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j7][1] | Active epic fixing the full-lane process-global flake class; these nodes may share it |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/fakey/test_gate_capacity_custom_e2e.py::test_synchronous_gate_answer_claims_and_releases_runner_slot_capacity_like_an_agent`
- **Repro:** `just check (loaded full lane)`

Three unowned nodes failed in loaded full-lane `just check` runs during epic sase-1q5's phases. Each passed on rerun on the same tree, and none is touched by its phase's diff. They are grouped by evidence, not by a proven shared root cause; the worker should split them by root cause.

- `tests/fakey/test_gate_capacity_custom_e2e.py::test_synchronous_gate_answer_claims_and_releases_runner_slot_capacity_like_an_agent`: `run_gate` was still alive after `join(_WAIT_TIMEOUT)` under a loaded 37-minute scoped suite (sase tool run check abbc07ba4dbb76f4bfddf69ce97d0192, 59,214 passed). An isolated rerun passed in 6 s. Reported by phase sase-1q5.3, note #1.
- `tests/ace/tui/test_node_jump_ladder.py::test_real_ace_page_query_clear_retry_records_the_live_transition`: failed in the full check lane (ToolRun ca21f9a45f6c297a802e8f97a8f40524, 59,205 passed and 3 failed after escalating on core-identity-changed). It passed together with the other failures under xdist on the clean base. Reported by phase sase-1q5.6, note #1.
- `tests/ace/tui/test_prompt_bar_hot_spare.py::test_reveal_matches_fresh_home[pairs1-]`: failed in the 44-minute full check lane (triage FLAKY) but passed in isolation on both the worked and the stashed base trees. Reported by phase sase-1q5.7, note #2.

Fail rate: 1 of 1 loaded full-lane run each, 0 serial or isolated failures. No bead search (node names, file names, error fragments) found an owner on 2026-10-31. Filed by the sase-1q5 land agent.

## Notes

[2026-11-27T15:08:19Z · 1h5] Carried over from duplicate sase-1tn (closed superseded): the gate-capacity node tests/fakey/test_gate_capacity_custom_e2e.py::test_synchronous_gate_answer_claims_and_releases_runner_slot_capacity_like_an_agent recurred in loaded full/parallel lanes and passed serially, independently reported by sase-1tj.land (2026-11-18, check c8fbf549a33e3fd56ae2869a4674661a), sase-1tz.2.1.land (2026-11-20) and sase-1tz.3.1.land (2026-11-20, 62291 passed / 2 failed). Local full-lane records show ~15 failures of this node 10-31..11-21.

## +1 Evidence

> **+1** by `sase-1tc.3.1.land` · 2026-11-18 07:14:40 EST
> **Observed since:** 2026-11-18 06:59:37 EST
>
> Proposed by sase-1tc.3.1.2 (note #1, agent sase-1tc.3.1.2--8), relayed by the sase-1tc.3.1 land agent: same test file, same load-only full-lane failure mode. Full 14-worker just check failed tests/ace/tui/test_prompt_bar_hot_spare.py::test_each_activation_mints_new_session with KeyError for missing component class text-area--gutter in PromptTextArea; same-tree serial rerun passed (1 pass, 7.04s). The phase diff touched no ACE prompt-bar files (chop launch journaling only). Different node from test_reveal_matches_fresh_home, so the worker should check whether both share the hot-spare mount/teardown root cause when splitting by root cause.
>
> **References:** file:explicit:b5e36a4c8108159a2d2d821e

> **+1** by `sase-1tz.1.1.land` · 2026-11-19 10:39:46 EST
> **Observed since:** 2026-11-19 10:35:52 EST
>
> Proposed by sase-1tz.1.1.1 (store_guard phase of epic sase-1tz.1.1, note #1), relayed by the sase-1tz.1.1 land agent: tests/ace/tui/test_prompt_bar_hot_spare.py failed in the 14-worker just check run with Textual KeyError for missing component class text-area--gutter, then passed targeted on both the edited tree and the clean base tree. The phase diff touched notification-store +1 coalescing only (no ACE prompt-bar files). Same load-only failure mode as the sase-1tc.3.1.land +1.

## References

- file:explicit:b5e36a4c8108159a2d2d821e

## Lineage

```mermaid
flowchart TD
    n0["sase-1q8: Unowned full-lane flakes seen during sase-1q5 phases: fakey gate-capacity join timeout, node-jump page query clear-retry, prompt-bar hot-spare reveal [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1tc.5.1.2][1] | Check whether owner suggestions from my check run track the pre-existing failures | 1 |
| read-by | [agent:sase-1tc.5.1.land][2] | Need duplicate scopes, closure reasons, and existing reproduction evidence for proposed follow-ups | 1 |
| read-by | [agent:sase-1tz.1.1.land][3] | Need the candidate prompt-bar hot-spare flake report | 1 |
| read-by | [agent:sase-1tz.3.1.2][4] | Confirm sase-1q8 tracks the gate capacity e2e flake | 2 |
| read-by | [agent:sase-1tz.3.1.land][5] | Confirm sase-1q8 names the gate-capacity join-timeout node | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tc.5.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tc.5.1.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.1.1.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.3.1.2/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.3.1.land/README.md

<!-- sase:referenced-by:end -->
