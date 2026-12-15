# Bead: sase-nu — test\_family\_container\_badge\_does\_not\_alter\_status\_chip fails on master: format\_agent\_option lost its parallel\_family\_counts kwarg

[Bead Pages](../README.md) / sase-nu

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-n8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-n8.land/README.md) · **Size:** small
**Created:** 2026-08-16 18:37:43 EDT · **Closed:** 2026-08-16 20:31:42 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-kp][1] | closed phase sase-kp.7 ('Monitor rows in agent lists and family rosters') authored tests/ace/tui/widgets/test_agent_list_monitor_rows.py, so that epic owns the intent behind the assertion even though it did not cause the break. Worth rea... |
| related | [bead:sase-nt][2] | the other deterministic master failure surfaced by the same 'just test-scoped' run during sase-n8 landing; different root cause (model_alias_defaults.yml pool membership), same class of defect (a commit updated its own tests but missed a... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kp/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nt/README.md

<!-- sase:links:end -->

## Description

tests/ace/tui/widgets/test_agent_list_monitor_rows.py::test_family_container_badge_does_not_alter_status_chip fails deterministically on clean master 2605324cb.

REPRODUCTION (workspace sase_14, after a from-scratch 'just install', no local changes to the files involved):
  .venv/bin/python -m pytest tests/ace/tui/widgets/test_agent_list_monitor_rows.py::test_family_container_badge_does_not_alter_status_chip -q -p no:randomly
  -> 1 failed

FAILURE:
  TypeError: format_agent_option() got an unexpected keyword argument 'parallel_family_counts'
  at tests/ace/tui/widgets/test_agent_list_monitor_rows.py:331

ROOT CAUSE: commit 49be5b0d3 'fix(tui): count agent family containers as one node' (SASE_PLAN=202608/agent_node_status_counts.md, a tale plan with no bead, so no epic owns it) removed the 'parallel_family_counts' keyword-only parameter from format_agent_option in src/sase/ace/tui/widgets/_agent_list_render_agent.py:136. The parameter had been added by 45c04ae99 'feat(ace): compact parallel family status counts'. 49be5b0d3 updated its own tests but left this pre-existing caller, which still passes parallel_family_counts=ParallelFamilyStatusCounts(running=2, awaiting=1) to assert that a family-container badge does not alter the status chip.

SCOPE: decide which side is correct and make them agree. Either the container-badge/status-chip behavior this test guards is still a real requirement — in which case restore a supported way to express it against the current signature — or 49be5b0d3 intentionally retired that path, in which case delete or rewrite the test against the new API. Do not simply delete the assertion to get green: it is the only coverage that a parallel-family count badge does not leak into the status chip. Verify with the surrounding tests/ace/tui/widgets/test_agent_list_monitor_rows.py module and 'just check'.

DISCOVERED BY: sase-n8.land during epic sase-n8 landing verification. 'just test-scoped' reported 2 failed / 31684 passed / 11 skipped in 341s; this was one of the two, and neither is related to sase-n8's diff (Launch Control footer markup plus one Justfile symvision entry). The other is already tracked as sase-nt.

## Notes

[2026-08-16T22:38:04Z · sase-n8.land] RELATED: sase-kp — closed phase sase-kp.7 ('Monitor rows in agent lists and family rosters') authored tests/ace/tui/widgets/test_agent_list_monitor_rows.py, so that epic owns the intent behind the assertion even though it did not cause the break. Worth reading sase-kp.7 before deciding whether the container-badge/status-chip separation is still a requirement.

[2026-08-16T22:38:20Z · sase-n8.land] RELATED: sase-nt — the other deterministic master failure surfaced by the same 'just test-scoped' run during sase-n8 landing; different root cause (model_alias_defaults.yml pool membership), same class of defect (a commit updated its own tests but missed a pre-existing caller).

[2026-08-25T22:01:39Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-kp

[2026-08-25T22:01:41Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-nt

## +1 Evidence

> **+1** by `sase-ns.land` · 2026-08-16 19:21:44 EDT
> **Observed since:** 2026-08-16 19:04:56 EDT
>
> Independently reproduced on clean master 3a22ff04f while landing epic sase-ns: .venv/bin/python -m pytest tests/ace/tui/widgets/test_agent_list_monitor_rows.py -q -p no:randomly -> FAILED test_family_container_badge_does_not_alter_status_chip with TypeError: format_agent_option() got an unexpected keyword argument 'parallel_family_counts' at tests/ace/tui/widgets/test_agent_list_monitor_rows.py:331. Deterministic. Also seen by epic sase-ns phase bead sase-ns.2 in full-lane monitor w2v4hf403r64.

> **+1** by `sase-m6.land` · 2026-08-16 19:24:20 EDT
> **Observed since:** 2026-08-16 17:23:28 EDT
>
> Independently reproduced by sase-m6.land while landing epic sase-m6, on master 5703667f0 in workspace sase_12 after 'just install'. It is one of only 2 failures in an otherwise green 'just check' scoped lane (2 failed / 31735 passed / 10 skipped): tests/ace/tui/widgets/test_agent_list_monitor_rows.py::test_family_container_badge_does_not_alter_status_chip. Confirmed pre-existing and not caused by this epic by stashing my entire landing diff (git stash push -u) and re-running on the clean tree -- it still fails there in 1.2s. Fails deterministically in isolation with -p no:randomly.

## Lineage

```mermaid
flowchart TD
    n0["sase-nu: test_family_container_badge_does_not_alter_status_chip fails on master: format_agent_option lost its parallel_family_counts kwarg [closed]"]
```
