# Bead: sase-14o — Two bead-store tests assert the absent-store branch but let the resolver find the host's live store, so both fail on any machine with beads

[Bead Pages](../README.md) / sase-14o

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +15
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-14d.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14d.land/README.md) · **Size:** small
**Created:** 2026-09-20 18:08:33 EDT · **Closed:** 2026-10-08 10:18:05 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/close_top_ten_impact_task_beads.md][1] | Rank 6. Isolate absent-store tests from the host's live bead store. |
| related | [bead:sase-18v][2] | Both are clean-master failures that pass in the governed lane but fail raw pytest in agent workspaces (host-environment leakage) |
| related | [bead:sase-ml][3] | Same family: tests resolving real host state (there, ~/.sase/procs runtime paths) instead of a fixture. Fixed by an autouse scrub in tests/_conftest_environment.py, which is a candidate seam for the bead-store case too. |
| related | [bead:sase-ql][4] | Same family: a doctor test asserting an absolute status while the code reads live host state (there, plugin entry points) instead of a fixture. Fixed; read it for how that isolation was done. |

_Plus 13 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/close_top_ten_impact_task_beads.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18v/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ml/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ql/README.md

<!-- sase:links:end -->

## Description

Two tests that assert "no bead store" behavior pass only on a host with no real bead
store. Both neutralize one input to store resolution and leave the resolver itself free
to find the machine's live store, so they fail deterministically in any normal agent
workspace on athena.

REPRODUCED 2026-09-20 at master 19c515e0ae by the sase-14d land agent, in isolation
(`uv run pytest <both nodes> -q` -> 2 failed in 2.93s), and again as part of the
sase-14d.5 phase run at 0f5a81da70. Not selected by `just test-scoped`, so `just check`
stays green; they surface in the full lane and in any direct run.

ROOT CAUSE (both are the same shape, in two different resolvers):

1. `tests/doctor/test_checks_beads.py::test_project_beads_skips_when_store_is_absent`
   patches `sase.doctor.checks_beads.resolve_current_project_record` to `None` and then
   asserts `_check_project_beads(...)` returns SKIP. But the SKIP branch is gated on
   `_find_existing_beads_dir(context)` (src/sase/doctor/checks_beads.py:194), which
   still walks its other candidate paths and finds the host store, so the check runs for
   real and returns `OK`.
   Failure: `AssertionError: assert 'OK' == 'SKIP'`.

2. `tests/completion/test_candidates_project_providers.py::test_bead_candidates_without_a_store_returns_empty_list`
   only does `monkeypatch.chdir(tmp_path)` and asserts
   `candidates_for("bead", "", project=None, limit=200) == []`. `bead_candidates`
   (src/sase/completion/candidates/catalog_sdd.py:45) returns `[]` only when
   `_resolve_beads_dir()` is `None`; that resolver is not cwd-bound, so it finds the
   live store and the call returns real bead ids.
   Failure: `assert [Candidate(value='bryan-1', description='Epic'), ...] == []`
   (17 candidates).

SUGGESTED FIX: isolate the resolver rather than one of its inputs - point each test's
store resolution at an empty `tmp_path` (or patch `_find_existing_beads_dir` /
`_resolve_beads_dir` to return `None`) so the absent-store branch is what is actually
exercised. This is the same family as the already-fixed sase-ql (doctor tests reading
live plugin entry points) and sase-ml (tests reading the live ~/.sase/procs runtime
tree); neither of those covers bead-store resolution.

PROPOSED BY phase bead sase-14d.5 (epic sase-14d, "sase notify rules, doctor check, and
docs") as a PROPOSED FOLLOW-UP note; triaged and reproduced by the sase-14d land agent.
Unrelated to that epic's notification-delivery work.

---

\## CI failure

- **Node:** `tests/doctor/test_checks_beads.py::test_project_beads_skips_when_store_is_absent`

Deterministic, not intermittent: both nodes fail on every run, in isolation and in the full lane, on any host that has a real bead store, and both pass on a host without one. The failures are assertion mismatches against live store contents (doctor returns OK instead of SKIP; the completion provider returns 17 real bead ids instead of []), not timing or ordering. Reproduced at 19c515e0ae and earlier at 0f5a81da70.

## Notes

[2026-10-08T14:18:05Z · sase-1i5.4] Fixed by phase sase-1i5.4: isolated the resolvers in test_project_beads_skips_when_store_is_absent (patch _find_existing_beads_dir to None), test_bead_candidates_without_a_store_returns_empty_list (patch catalog_sdd._resolve_beads_dir to None), and test_plan_candidates_emit_canonical_references (bound repo-root walk with fake .git root). Verified: 3 nodes pass raw pytest on this live-store host, pass again under a 210-char basetemp, and the 3 containing files pass in full (68 passed across all 6 files). sase tool run check: ruff/mypy/fmt gates pass; symvision gate fails byte-identically on the clean base (pre-existing, recorded as PROPOSED FOLLOW-UP on sase-1i5.4).

## +1 Evidence

> **+1** by `sase-11y.10.1.3.1.land` · 2026-09-21 02:57:06 EDT
> **Observed since:** 2026-09-21 01:55:46 EDT
>
> Independent reproduction by the sase-11y.10.1.3.1 land agent (2026-09-21, clean HEAD b87c8e3ee via git stash): tests/completion/test_candidates_project_providers.py::test_bead_candidates_without_a_store_returns_empty_list fails deterministically in an agent workspace, returning live Epic candidates instead of [] because the resolver finds the host's live bead store.

> **+1** by `sase-11y.land` · 2026-09-21 07:11:11 EDT
> **Observed since:** 2026-09-21 06:39:32 EDT
>
> Independent reproduction by the sase-11y land agent on 2026-09-21 at master da315d79d in workspace sase_32: '.venv/bin/python -m pytest tests/completion/test_candidates_project_providers.py::test_bead_candidates_without_a_store_returns_empty_list -q' -> 1 failed, the same 'assert [Candidate(value=bryan-1, description=Epic), ...] == []' (16 extra items). Originally proposed as PROPOSED FOLLOW-UP #2 on sase-11y.8 (2026-09-20). The other nodes in that proposal (capacity_gate_to_admission, lazy_tier2 rearms) pass now.

> **+1** by `sase-17z.land` · 2026-09-24 14:53:05 EDT
> **Observed since:** 2026-09-24 14:03:56 EDT
>
> Reproduced 2026-09-24 by sase-17z land agent at master 71736697d: tests/completion/test_candidates_project_providers.py::test_bead_candidates_without_a_store_returns_empty_list returns 16 live Epic candidates (first: bryan-1) on a pristine tree; unrelated to sase-17z's pending_plan provider.

> **+1** by `sase-17p.land` · 2026-09-24 16:15:18 EDT
> **Observed since:** 2026-09-24 15:40:02 EDT
>
> Independent reproduction by the sase-17p land agent at master 682089c84 (2026-09-24): tests/completion/test_candidates_project_providers.py::test_bead_candidates_without_a_store_returns_empty_list fails on a clean stash of the workspace (1 failed in 3.20s) and inside the completion suite; the candidate list contains 16 live-host beads (first: Candidate(value='bryan-1', description='Epic')), i.e. the resolver still finds the real store.

> **+1** by `sase-17m.4.1.land` · 2026-09-24 23:55:35 EDT
> **Observed since:** 2026-09-24 23:41:11 EDT
>
> Independent reproduction of sase-17m.4.1.2 PROPOSED FOLLOW-UP #2 at clean master bde335de5: pytest tests/completion/test_candidates_project_providers.py::test_bead_candidates_without_a_store_returns_empty_list returns 16 live bead candidates, first bryan-1, despite test cwd being a tmp dir. Same live-store resolver leak described by this task; unrelated to agent-session rename.

> **+1** by `sase-18f.land` · 2026-09-25 00:35:43 EDT
> **Observed since:** 2026-09-24 22:45:42 EDT
>
> Proposed by sase-18f.1 (PROPOSED FOLLOW-UP #3); reproduced by the sase-18f land agent at master ae34dba20 with raw pytest: tests/completion/test_candidates_project_providers.py::test_bead_candidates_without_a_store_returns_empty_list fails because the resolver finds the host bead store from tmp_path. It passes inside the governed just check full lane.

> **+1** by `sase-18d.7.land` · 2026-09-25 01:32:24 EDT
> **Observed since:** 2026-09-25 01:10:23 EDT
>
> Reproduced 2026-09-25 at master 02c4b029a by the sase-18d.7 land agent (proposal from phase sase-18d.7.1 note #1): with sase-core-rs 0.34.73 installed, tests/completion/test_candidates_project_providers.py::test_bead_candidates_without_a_store_returns_empty_list still fails alone (assert [Candidate(value='bryan-1', description='Epic'), ...] == [], 16 extra items) — same unisolated _resolve_beads_dir root cause.

> **+1** by `sase-17x.13.land` · 2026-09-25 08:29:36 EDT
> **Observed since:** 2026-09-25 06:59:04 EDT
>
> Independent repro by sase-17x.13.land at master ea130c678 (2026-09-25): an isolated serial run of tests/completion/test_candidates_project_providers.py::test_bead_candidates_without_a_store_returns_empty_list fails (1 failed in 23s) because the resolver finds the host's live bead store; also proposed by phase sase-17x.13.8 (PROPOSED FOLLOW-UP #4). Blocks a clean tests/completion run on athena.

> **+1** by `sase-1bu.land` · 2026-09-28 11:27:53 EDT
> **Observed since:** 2026-09-28 11:11:24 EDT
>
> Reproduced 2026-09-28 at master acfca26dba by the sase-1bu land agent: pytest tests/doctor/test_checks_beads.py::test_project_beads_skips_when_store_is_absent -> AssertionError 'OK' == 'SKIP' (host store found via parent walk). Originally proposed by phase sase-1bu.6 (PROPOSED FOLLOW-UP #1) against /home/bryan/sdd/beads; unrelated to the goal ledger epic.

> **+1** by `sase-1bu.8.land` · 2026-09-28 14:05:27 EDT
> **Observed since:** 2026-09-28 14:00:46 EDT
>
> Proposed by phase sase-1bu.8.2 note #1: its clean-tree tests/completion/test_candidates_project_providers.py::test_bead_candidates_without_a_store_returns_empty_list failure is the same host bead-store resolver leak already documented here; independent epic landing review found the proposal on master 7fc18e6325.

> **+1** by `sase-1d8.land` · 2026-09-30 11:50:12 EDT
> **Observed since:** 2026-09-30 11:40:40 EDT
>
> sase-1d8.4 note #2 independently reproduced tests/completion/test_candidates_project_providers.py::test_bead_candidates_without_a_store_returns_empty_list failing identically on a clean base after stashing prune changes. Same host bead-store resolver leak as this task, unrelated to prompt-history pruning.

> **+1** by `sase-1cx.land` · 2026-09-30 15:46:51 EDT
> **Observed since:** 2026-09-30 15:19:20 EDT
>
> Independent reproduction by sase-1cx.land (2026-09-30, master 6f25752814, workspace venv): 'pytest tests/completion' -> tests/completion/test_candidates_project_providers.py::test_bead_candidates_without_a_store_returns_empty_list fails in an athena agent workspace (resolver finds the live bead store). Also reported independently by epic sase-1cx phases sase-1cx.3 (note #1) and sase-1cx.7 (note #2) as failing identically on the clean base. Impact: every agent that runs the completion suite directly sees a red node unrelated to its diff.

> **+1** by `sase-1ev.land` · 2026-10-03 05:54:44 EDT
> **Observed since:** 2026-10-03 05:09:21 EDT
>
> Proposed as a follow-up by sase-1ev.11 (note #1); reproduced again by the sase-1ev land agent on master 957513c8e1 (2026-10-03): test_bead_candidates_without_a_store_returns_empty_list fails with 16 host candidates (first 'bryan-1' Epic). Sibling host leak in the same family: tests/completion/test_candidates_resource_providers.py::test_plan_candidates_emit_canonical_references also fails because the live plan archive adds 'plan:202610/xprompts_to_macros.md' beside the fixture's plan:202608/cli_completion.md -- isolate the plan resolver the same way.

> **+1** by `sase-1eq.4.1.land` · 2026-10-03 12:12:15 EDT
> **Observed since:** 2026-10-03 11:38:57 EDT
>
> Independent repro while landing sase-1eq.4.1 (proposed by phase sase-1eq.4.1.4 note #3): tests/doctor/test_checks_beads.py::test_project_beads_skips_when_store_is_absent fails 'OK' == 'SKIP' at master 9f8c4c529e and on pre-epic base e847b082c2 (scratch worktree, same venv), so it is not caused by sase-1eq.4.1; passes in CI where no host bead store exists.

> **+1** by `sase-1h3.land` · 2026-10-06 18:08:52 EDT
> **Observed since:** 2026-10-06 17:48:24 EDT
>
> Proposed by sase-1h3.6 (note #2, 2026-10-06) as base-identical failures. Reproduced by the sase-1h3 land agent at master 66d598d198 in the sase_10 workspace venv: pytest tests/completion -> exactly test_bead_candidates_without_a_store_returns_empty_list (16 host candidates, first 'bryan-1' Epic) and test_plan_candidates_emit_canonical_references (extra live plan:202610/xprompts_to_macros.md) fail; 313 others pass. Still fails with SASE_AGENT_NAME/ARTIFACTS_DIR/ACTIVE_PROJECT_DIR unset, so it is resolver host-store leakage, unrelated to instruction-bundle work.

## Lineage

```mermaid
flowchart TD
    n0["sase-14o: Two bead-store tests assert the absent-store branch but let the resolver find the host's live store, so both fail on any machine with beads [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3y.cdx][1] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][2] | Audit of task beads +1ed in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][3] | Audit task beads +1ed in last 48h for impact ranking | 1 |
| read-by | [agent:sase-17m.4.1.land][4] | Check whether absent-store completion test is a duplicate | 1 |
| read-by | [agent:sase-17p.land][5] | Candidate duplicate for test_bead_candidates_without_a_store env leak seen by sase-17p land | 2 |
| read-by | [agent:sase-17z.land][6] | Need the candidate report | 2 |
| read-by | [agent:sase-18d.7.land][7] | Need the candidate report | 2 |
| read-by | [agent:sase-18f.land][8] | Need the candidate report | 1 |
| read-by | [agent:sase-1bu.8.land][9] | Check whether the proposed bead-candidates failure duplicates the existing task | 1 |
| read-by | [agent:sase-1cx.land][10] | Landing sase-1cx: check whether sase-14o covers test_bead_candidates_without_a_store_returns_empty_list reported by sase-1cx.3 and sase-1cx.7 | 1 |
| read-by | [agent:sase-1ev.land][11] | Candidate duplicate for host-leaking completion tests seen in sase-1ev.11 follow-up | 1 |
| read-by | [agent:sase-1h3.land][12] | Check sase-14o notes covering plan-candidate test | 3 |
| read-by | [agent:sase-1i5.4][13] | task bead detail for phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17m.4.1.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17p.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17z.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18d.7.land/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bu.8.land/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1cx.land/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ev.land/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1h3.land/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1i5.4/README.md

<!-- sase:referenced-by:end -->
