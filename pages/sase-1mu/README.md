# Bead: sase-1mu — test\_existing\_typeahead\_seeds\_finder\_query raises NoMatches for #existing-finder-preview-body in a Full CI 3.13 leg

[Bead Pages](../README.md) / sase-1mu

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1mk.9.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1mk.9.land.md) · **Size:** large
**Created:** 2026-10-18 23:52:35 EDT

## Description

\## Flake report

- **Test:** `tests/ace/tui/actions/test_prompt_mini_macro_location_flow_existing.py::test_existing_typeahead_seeds_finder_query`
- **Repro:** `.venv/bin/python -m pytest -n 8 tests/ace/tui/actions/test_prompt_mini_macro_location_flow_existing.py (repeat under Full CI-like load)`

Proposed by phase sase-1mk.9.3 (note #4, epic sase-1mk.9) and triaged by the sase-1mk.9 land agent.

Full CI 39164596460 (master 457dd728d5, 2026-10-18) job 117787890929 `full / test (3.13)` failed this node with `textual.css.query.NoMatches: No nodes match '#existing-finder-preview-body'`. The traceback runs from the `release.wait(timeout=10)` slow-rows patch at tests/ace/tui/actions/test_prompt_mini_macro_location_flow_existing.py:264 into `app.run_test` teardown (textual message_pump dispatch). That suggests the finder preview body was queried after the finder was unmounted or before it composed, while the typeahead keys were pressed during a held `_load_unified_save_rows` call.

Fail/pass: 1 failure, in the 3.13 leg only. The node passed in the 3.12 and 3.14 legs of the same run. It also passed in every later Full CI (39172267490 at 5fe54b5974, 39178872128 at 1276b73b8b, 39187446189 at dd963c0fa6) and in every Master Gate shard since. It never reproduced serially; no local stress run has been done. The epic did not cause it: none of sase-1mk.9's phases touched the mini-macro location flow.

## Notes

[2026-11-03T16:23:37Z · sase-1r2.3] TAKEN OVER by sase-1r2.3: no live owner found; Full CI run 413120 reproduced the existing typeahead NoMatches failure on 2026-11-01. Current master passes the node serially; I will check parallel load and record the outcome.

## +1 Evidence

> **+1** by `sase-1nn.land` · 2026-10-23 18:22:01 EDT
> **Observed since:** 2026-10-23 17:02:07 EDT
>
> Recurrence in Master Gate, seen by the sase-1nn land agent: run 39998578927 at b97e6c4b91 (2026-10-23), job 120568719836 'test (7)', failed tests/ace/tui/actions/test_prompt_mini_macro_location_flow_existing.py::test_existing_typeahead_seeds_finder_query with 'textual.css.query.NoMatches: No nodes match #existing-finder-preview-body on ExistingDefinitionFinderModal()' (1 failed, 7076 passed). Shard 7 passed at the next SHAs (bdec291c77 run 39999666909, 62c5934eb6 run 40021072711), so it is still intermittent. That runner had textual 8.2.8 (unpinned .[dev]), so the 8.2 resize/refresh timing changes may matter (see sase-1cs).

> **+1** by `sase-1nn.8.4.3.land` · 2026-10-24 22:15:04 EDT
> **Observed since:** 2026-10-24 21:59:20 EDT
>
> Independent recurrence read while landing sase-1nn.8.4.3: Full CI 40138926091 attempt 2 at 87827788c2, Python 3.14 job 121024210005, test_existing_typeahead_seeds_finder_query raises NoMatches for #existing-finder-preview-body; 3.13 job 121024210021 fails only unrelated terminology. Same exact-node owner, no new local reproduction.
>
> **References:** file:explicit:eca15519850917b7992759fe

> **+1** by `sase-1n6.5.1.5.2.1.3.land` · 2026-10-25 14:43:04 EDT
> **Observed since:** 2026-10-25 14:35:15 EDT
>
> Proposed by sase-1n6.5.1.5.2.1.3.2 note 4; relayed during its epic landing. Full CI 40199727112 attempt 1 at 7423fa8380eceee38cc3e4fbb37dceb2feb8b641 failed only test_existing_typeahead_seeds_finder_query in Python 3.13 with NoMatches for existing-finder-preview-body; positive collection 57521, one failure. Same node passed locally in the phase and in published qualification 40189341606 and scheduled source 40189680772 at the identical SHA. Retained original run and failure evidence corroborate this existing node-specific task; no new local reproduction claimed and no causal qualification change.
>
> **References:** file:explicit:dfa30156a15eeca38cbfce64

## References

- file:explicit:eca15519850917b7992759fe
- file:explicit:dfa30156a15eeca38cbfce64

## Lineage

```mermaid
flowchart TD
    n0["sase-1mu: test_existing_typeahead_seeds_finder_query raises NoMatches for #existing-finder-preview-body in a Full CI 3.13 leg [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1n6.5.1.5.2.1.3.land][1] | Verify duplicate typeahead flake proposal from sase-1n6.5.1.5.2.1.3.2 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1n6.5.1.5.2.1.3.land/README.md

<!-- sase:referenced-by:end -->
