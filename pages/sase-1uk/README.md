# Bead: sase-1uk — Recent-window short-circuit drops live successors from ACE-run continuation planning

[Bead Pages](../README.md) / sase-1uk

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +6
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-ae.agent\_artifact\_run\_retention.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-ae.agent_artifact_run_retention.0/README.md) · **Size:** small
**Created:** 2026-11-20 21:19:43 EST · **Closed:** 2026-11-27 10:08:54 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:7c7d7cf2b3648dc17dcac646 | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/core/agent_artifact_run_retention_candidates.py` (`collect_ace_run_retention_candidates`; introduced in `92dc6274e5` as the keep-recent short-circuit in `agent_artifact_run_retention.py`)

`test_plan_protects_live_continuation_ancestry_from_audit_probe` fails because continuation planning is called only with out-of-window dirs. A live successor in the keep-recent window (`202609…`, `keep_recent_months=2`) is omitted, so the older ancestor (`202605…`) is selected instead of protected with `continuation_ancestry`.

The sibling tests that keep both runs out of window (`test_plan_protects_pending_delivery_ancestry`) still pass. Record scan short-circuit for recent dirs can stay; continuation planning still needs the recent live run in the graph.

Reproduced on the pre-split monolith (`git checkout HEAD -- src/sase/core/agent_artifact_run_retention.py`) and after the split. `sase tool run check` run `f3d3931dc0a26143ace1ff5687717330` labeled it NEW.

\## Repro

\```bash
.venv/bin/pytest tests/core/test_continuation_retention.py::test_plan_protects_live_continuation_ancestry_from_audit_probe -q
\```

\## Impact

ACE-run retention preview can select an old ancestor while a live recent successor still points at it. Apply already refuses mutation, but preview/quarantine review can list a run that must stay.

---

\## Bug

- **Location:** `src/sase/core/agent_artifact_run_retention_candidates.py collect_ace_run_retention_candidates (92dc6274e5 keep-recent short-circuit)`

.venv/bin/pytest tests/core/test_continuation_retention.py::test_plan_protects_live_continuation_ancestry_from_audit_probe -q

Preview can select an old ancestor while a live recent successor still points at it

## Notes

[2026-11-21T15:43:47Z · sase-1ut.land] Retained independent landing reproduction for proposing phase sase-1ut.2: file:explicit:7c7d7cf2b3648dc17dcac646 records the exact line-90 failure and 48 passing gate/carry tests.

[2026-11-27T15:08:54Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: Fixed by 8cfdf6c2ee (2026-11-22 17:02Z, ancestor of HEAD): collect_ace_run_retention_candidates now passes all_dirs (incl. keep-recent dirs) to plan_continuation_run_retention (agent_artifact_run_retention_candidates.py:103-112). All six +1s predate the fix; test_plan_protects_live_continuation_ancestry_from_audit_probe still present and not skipped.

## +1 Evidence

> **+1** by `sase-1tz.4.1.land` · 2026-11-21 07:32:53 EST
> **Observed since:** 2026-11-21 07:23:18 EST
>
> Independent repro by sase-1tz.4.1 land agent on current master 39b594a30c (2026-11-21): tests/core/test_continuation_retention.py::test_plan_protects_live_continuation_ancestry_from_audit_probe fails deterministically (assert old not in selected at line 90). Originally proposed by phase sase-1tz.4.1.10 note #4, which bisected it: passes at 6b444fcdef, fails at 92dc6274e5 (perf(housekeeping) keep-recent short-circuit). Not caused by epic sase-1tz.4.1.

> **+1** by `sase-1ut.land` · 2026-11-21 10:38:58 EST
> **Observed since:** 2026-11-21 10:34:29 EST
>
> Independent reproduction during sase-1ut landing at 07411341e3: tests/core/test_continuation_retention.py::test_plan_protects_live_continuation_ancestry_from_audit_probe fails at line 90 (old ancestor selected); 48 focused gate/carry/finalizer tests pass. This is the exact PROPOSED FOLLOW-UP from sase-1ut.2 note #1. Root cause and pre-epic introduction match 92dc6274e5; not caused by sase-1ut.

> **+1** by `sase-1uu.land` · 2026-11-21 13:14:43 EST
> **Observed since:** 2026-11-21 13:10:07 EST
>
> Proposed by sase-1uu.2 (PROPOSED FOLLOW-UP #1): test_plan_protects_live_continuation_ancestry_from_audit_probe failed on the clean base during that phase's full lane, identical with the phase stashed. Reproduced again by the sase-1uu land agent on master 333f244b50 (isolated pytest run: 1 failed). Same node and root cause as this task; not caused by epic sase-1uu (artifact-link aggregate work).

> **+1** by `tailnet-1e.5.1.land` · 2026-11-21 22:02:40 EST
> **Observed since:** 2026-11-21 21:54:30 EST
>
> Proposing bead tailnet-1e.5.1.2 note #10. Landing review independently read failed Master Gate 44968619487 logs: test_plan_protects_live_continuation_ancestry_from_audit_probe selects the protected old ancestor. The phase observed the same node in parent 44967887731 and successor 44970605604. Source review confirms pre-admission keep-recent filtering remains in retention candidates; this is the existing live-successor/continuation graph defect, not admission work.

> **+1** by `tailnet-1e.8.1.land` · 2026-11-22 08:00:55 EST
> **Observed since:** 2026-11-22 07:55:27 EST
>
> Proposing bead tailnet-1e.8.1.1 note #3(3) independently reproduced test_plan_protects_live_continuation_ancestry_from_audit_probe on clean dcac14d and the tribe-scope branch. Landing matched the exact node and inspected the pre-epic keep-recent filtering; this is the same missing-live-successor graph defect. No new reproduction or fix is claimed in this land turn.

> **+1** by `1f5--2` · 2026-11-22 10:16:07 EST
> **Observed since:** 2026-11-22 10:07:08 EST
>
> Independent repro on sase_12 at 3a9eb9d96f plus dirty import-cycle tree: tests/core/test_continuation_retention.py::test_plan_protects_live_continuation_ancestry_from_audit_probe failed at line 90 (old ancestor selected). just check run af5fee1cac58e5627d6ec27ea0e24d93 labeled it NEW. Cause matches keep-recent short-circuit omitting the live 202609 successor from continuation planning. Fixing in this tree by planning continuation over all dirs while keeping the record-scan short-circuit.

## Lineage

```mermaid
flowchart TD
    n0["sase-1uk: Recent-window short-circuit drops live successors from ACE-run continuation planning [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1tz.4.1.land][1] | Land sase-1tz.4.1: check whether this matches a phase PROPOSED FOLLOW-UP | 1 |
| read-by | [agent:sase-1uu.land][2] | Candidate duplicate for the sase-1uu.2 continuation-retention follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1uu.land/README.md

<!-- sase:referenced-by:end -->
