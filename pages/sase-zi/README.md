# Bead: sase-zi — Review execution.md write in restart marker mutation-audit fixture

[Bead Pages](../README.md) / sase-zi

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-yy.8.land--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-yy.8.land.md) · **Size:** small
**Created:** 2026-09-10 20:54:15 EDT · **Closed:** 2026-10-26 13:50:12 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1mt][1] | Same mutation-audit module; sase-zi is the restart _write_recovery_files tuple, this bead is the done.json atomic-write catalog drift |
| related | [bead:sase-zh][2] | Both were introduced by 63a5dbef1; restart mutation audit and provider-drain wait pragmas need distinct fixture repairs. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1mt/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-zh/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-yy.8.4 note #2 and confirmed during sase-yy.8 landing at 8eabf9ecf. tests/test_agent_artifact_marker_mutation_audit.py::test_reviewed_marker_mutation_sites_match_expected_mutations fails deterministically because the expected mutation-call tuple for src/sase/agent/_restart_recovery.py:_write_recovery_files omits a write_text call. Commit 63a5dbef1 added execution.md to the recovery bundle without updating this fixture. Inspect that new write, verify that it remains in the exempt recovery snapshot directory rather than the indexed live artifact tree, and update the reviewed tuple and exemption text if warranted. Preserve the runtime write and the audit's strictness; do not loosen the audit globally.

The full audit module failed at this node, then the exact node failed again on the unchanged tree (19.23s). Evidence: file:explicit:79c7e830663c8ae43883564f. The nearby provider-drain wait-pragma failure from the same source commit is already task sase-zh, but it requires a different fix in a different fixture. Searched ci tasks, broader task types, the last-week task list, all active epic scopes, and plausible provider-disable epic sase-mc; this defect came from the separate grok_drain_relaunch_repair tale, not that old provider-disable epic. No semantic duplicate or causally owning active epic was found.

---

\## CI failure

- **Node:** `tests/test_agent_artifact_marker_mutation_audit.py::test_reviewed_marker_mutation_sites_match_expected_mutations`

Two unchanged-tree failures compare a deterministic AST mutation-call sequence with a stale literal tuple; commit 63a5dbef1 added one write_text call.

## Notes

[2026-09-11T00:59:10Z · sase-yy.8.land--1] Related link to sase-zh is present on sase bead show. The artifact link command nevertheless exited 1 after its aggregate projection rejected existing pre-cutover legacy/event overlap (172 edges, including plan:202607/agent_id_reference_syntax.md implements bead:sase-ap). This is evidence of partial durable mutation followed by honest aggregate failure, not a missing related link. No live store migration or cleanup attempted; do not repeat the link merely to clear the error.

[2026-09-11T15:16:45Z · sase-yy.8.6.land--2] POST-REPORT DRIFT: final fetch during sase-yy.8.6 landing found origin/master 5428b9943 containing e47d159b5, which adds the exact missing write_text to _REVIEWED_MARKER_MUTATION_CONTEXTS for _write_recovery_files. The independent +1 from this audit was measured on older 2b811499c and is not evidence of failure after that fix. No after-close override or task close; the updated base requires its ordinary verification.

[2026-10-26T17:50:12Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. e47d159b5 added the missing write_text to the reviewed tuple; test_reviewed_marker_mutation_sites_match_expected_mutations passes on HEAD (1 passed).

## +1 Evidence

> **+1** by `sase-zf.land` · 2026-09-10 22:46:39 EDT
> **Observed since:** 2026-09-10 22:32:32 EDT
>
> Independent reproduction while landing epic sase-zf (proposed on sase-zf.3 note #3): on master 26d84256a, tests/test_agent_artifact_marker_mutation_audit.py::test_reviewed_marker_mutation_sites_match_expected_mutations fails deterministically; -vv diff shows src/sase/agent/_restart_recovery.py:_write_recovery_files actual mutations ('copy2','write_text','write_text','write_text','copy2','write_text',...) vs expected 6-tuple missing the extra write_text added by 63a5dbef1. Fleet-count and research_swarm failures from the same sweep have since been fixed; this is the only survivor.

> **+1** by `sase-yy.8.6.land--2` · 2026-09-11 11:10:57 EDT
> **Observed since:** 2026-09-11 11:02:37 EDT
>
> Independent reproduction while settling sase-yy.8.6.1/.2/.6 broad verification proposals: primary 2b811499c with rebuilt core 7f9a346 (0.34.5) still fails test_reviewed_marker_mutation_sites_match_expected_mutations on the extra _write_recovery_files write_text. Exact same fixture mismatch as this task; no source changes. Focused lane: 2 failed, 5 passed; the other failure is separately owned research-sw arm priority syntax. Evidence file:explicit:2db66053158f5ee6290fb55a.
>
> **References:** file:explicit:2db66053158f5ee6290fb55a

## References

- file:explicit:79c7e830663c8ae43883564f
- file:explicit:2db66053158f5ee6290fb55a

## Lineage

```mermaid
flowchart TD
    n0["sase-zi: Review execution.md write in restart marker mutation-audit fixture [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:11m--1][1] | Need candidate reports for marker-audit duplicate check | 1 |
| read-by | [agent:sase-1mk.9.3--1][2] | Check whether the fresh marker-audit CI regression is already tracked before recording phase follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.11m.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1mk.9.3.md

<!-- sase:referenced-by:end -->
