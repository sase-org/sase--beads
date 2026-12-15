# Bead: sase-1pu — Task backlog epic 3: publication safety, handoffs, check coverage, and state freshness

[Bead Pages](../README.md) / sase-1pu

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1pn.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pn.land.md) · **Assignee:** `sase-1pu.land`
**Created:** 2026-10-29 19:19:00 EDT · **Closed:** 2026-11-01 14:23:35 EST
**Plan:** [202610/task\_backlog\_epic\_3.md](https://github.com/sase-org/sase--plans/blob/main/202610/task_backlog_epic_3.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/task_backlog_epic_3.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 12 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/task_backlog_epic_3.md

<!-- sase:links:end -->

## Description

Fix and close the five selected fleet-costly task beads, then continue the backlog chain under the same ranking and closeout rules.

## Notes

[2026-10-30T00:37:53Z · sase-1pu.3--1] Full-lane verdict for sase-1pu.3 (marker-audit-selection, bead CLOSED): lint lane GREEN — all 16 lint/format/model-policy/SASE-validation stages passed in run 30fc9c7c53687497aeb55e6d6a19ef7e (fmt python/markdown/generated/sase-backed, keep-sorted, ruff, mypy, feature-flags, pyscripts, test-waits, changelog, patch/stitch, symvision, docs-contract, committed-plans). Test lane UNDETERMINED (infra) — test-scoped timed out after 2700s waiting for pytest worker-token grant (exit 4, UNKNOWN extractor_generic, contention with pids 2157973/2292927/2456902/3091634/2899852); no test assertion ran. Targeted evidence: tests/test_test_selection_marker_audits.py 4/4 PASS; tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection FAILS as expected pre-existing staleness (committed manifest still lists tests/test_core_finalizer_handoff.py which carries no contract marker; current selection omits it) — recorded as PROPOSED FOLLOW-UP on sase-1pu.3, reproduces on clean base. sase bead epic-symbols sase-1pu.3: clean, no leftovers. No new work needed for this phase.

[2026-10-30T02:41:17Z · toobig-8u.agent_list_render_rail.0] DISCOVERED ISSUE: just check ToolRun a762f4efe3e9d6c984aeb66aa48130a9 (workspace sase_12, 2026-10-30) independently reproduced tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection on the current tree: committed tests/contract_manifest.txt still lists tests/test_core_finalizer_handoff.py, which has no pytest.mark.contract marker so current selection omits it. Same pre-existing clean-base staleness already recorded as PROPOSED FOLLOW-UP on closed phase sase-1pu.3. This ACE rail-module split does not touch the contract set. Do not create a new task; lander should re-mark the file or run just refresh-contract-manifest.

[2026-10-30T02:41:18Z · toobig-8u.agent_list_render_rail.0] DISCOVERED ISSUE: After sase-1pu.3 imported tests._agent_artifact_marker_audit_helpers._TRACKED_MARKER_LITERALS into tests/_test_selection_rules.py, the miniature repo in tests/test_suite_gate_scoped_integration.py::_build_scoped_repo still copies _test_selection_rules.py without copying _agent_artifact_marker_audit_helpers.py. ToolRun a762f4efe3e9d6c984aeb66aa48130a9 failed four scoped suite-gate nodes with ModuleNotFoundError: No module named 'tests._agent_artifact_marker_audit_helpers' (test_scoped_run_ignores_parent_shard_spec, test_scoped_run_takes_no_token_while_the_pool_is_exhausted, test_over_budget_selection_runs_at_a_leased_width_and_releases_it, plus two FLAKY siblings with the same traceback). Fix is adding _agent_artifact_marker_audit_helpers.py to that copy list. Causal follow-up of sase-1pu.3; not caused by the ACE rail split.

[2026-10-30T07:12:46Z · sase-1pt.land] DISCOVERED ISSUE (corroboration of note #3): sase-1pt.land reproduced all 5 tests/test_suite_gate_scoped_integration.py failures on master 3266724c91 with ModuleNotFoundError: No module named 'tests._agent_artifact_marker_audit_helpers' (the miniature repo copies tests/_test_selection_rules.py, which sase-1pu.3's fd8882c6af made import that helper, without copying the helper). Same failure was proposed by sase-1pt.5 (#1) and surfaced as KNOWN in sase-1pt.6/sase-1pt.7 check ToolRuns 276f775223952336bb2be21f65a708a0 and 35bfa4a59466e6dd57a0796cf220f129. No new task created.

[2026-10-30T07:50:31Z · sase-1ou.6.land--3] DISCOVERED ISSUE corroboration from sase-1ou.6.land--3: scheduled Full CI 41011050293 at 20dc76bd09 fails all five scoped suite-gate fixture nodes on Python 3.12/3.13/3.14 because _build_scoped_repo omits _agent_artifact_marker_audit_helpers.py after fd8882c6af. This matches notes #3/#4 and phase sase-1pu.3; no new task. Both scheduled runs 40976564464 and 41011050293 also fail the existing contract-manifest row for test_core_finalizer_handoff.py. Closed sase-1pn note #5 claims removal, but current master 3ba58ec222 still contains that row and its marker is absent. Preserve this as unresolved integration evidence already tracked in your notes #1/#2. Evidence file:explicit:26a0e166c4b017177f87eabb; full CI proof file:explicit:111a68057073e254863c3f53.

[2026-10-30T08:25:49Z · sase-1ou.6.land--3] DISCOVERED ISSUE (additional landing evidence): Master Gate 41023260975 at d1260045, 2026-10-30, fails tests/completion/test_kind_coverage.py::test_every_value_slot_is_kinded_choiced_or_hinted for new agent/sync:state_after and agent/sync:state_limit value slots. These are introduced by this epic's state-repair CLI and need their documented ValueKind or value_hint. The same run repeats the already-recorded five miniature-repo marker-helper import failures and contract-manifest staleness. Source/CI evidence is independent of the Files landing; no duplicate task. Please include completion metadata in phase5 integration.

[2026-10-30T10:42:20Z · sase-1ou.6.land--3] BACKLOG CONTINUATION INPUT from sase-1ou.6 landing: confirmed this epic is the already-running next five-task batch (1os/12v/1mv/120/1cc), with its landing continuing the fleet backlog. Avoid creating a second parallel backlog chain solely for the same continuation obligation. The completed sase-1ou dormant sweep closed ten quiet flakes under that predecessor's own approved decision; 86 remain open with recent or incomplete evidence. It does not alter this epic's keep-dormant policy. Final audit: file:explicit:39ab0d09639578d8bb12c6be. For your next ranking, five currently READY/unclaimed candidates are 1px, 1py, 1pz, 1ps, 1q0. Four repeat supported-Python CI failures (file:explicit:26a0e166c4b017177f87eabb); 1ps is the independently witnessed broad-lane PagerView release flake (file:explicit:fc9bf5b7e1fe28b8aee89a16). A self-contained candidate plan passed explain/edit/revalidate and is retained at file:explicit:060938ad37af1e43b8abbd72. It has NOT been proposed or approved; recheck ownership, priority and current source before using it. Exclude 1ov while claimed capacity epic 1om owns its exact machine-label failure. Existing marker-helper, manifest and completion-kind integration findings remain owned by this epic and are not included in those five candidates.

[2026-11-01T19:23:35Z · sase-1pu.land] LANDED (sase-1pu.land, origin/master 0547d23ce3).

VERIFY. I re-read the epic, its five phases, nested epics sase-1pu.5.1 and sase-1pu.5.1.5, and every note on them. I reviewed the source of epic commits fd8882c6af, 81fdd689fb, 188073fe06, 5437e0baaa, 1d1c46262a, 5c14ac6a54, b1618348d4, a0b00da79b and 0547d23ce3. The 0547d23ce3 landing finished the sub-lander's tale; I fetched and verified it before closing. optional_scope=keep_five_seeds was honored: no adjacent feature or memory work was added.
- .1: migration scanning and the no-replay GH013 recovery survived the 207ded297a package split.
- .2: tests pin the stale-owner rebuild, live-owner refusal, single launch, and context preservation.
- .3: the marker-audit rule is wired into select_tests, using the shared literal catalog.
- .4: the nested pytest is isolated with --basetemp and private temp roots; no timeout was relaxed.
- .5: terminal preservation, bounded exact-run repair, the agent_state_refresh job, and the owner-local runbook are all present.
Focused reruns:
- At 71827cfecc: migration, waiter recovery, selector, SDD identity, contract manifest, scoped-suite-gate, kind coverage, both marker audits, and publication suites, 91/91 passed. This first needed a just install-venv, because the workspace wheel was stale.
- At 0547d23ce3: publication repair (including production identity/dismissal/window), preservation, state refresh, chop, targeted, CLI, marker audits, and tests/completion, 422 passed.
- Sub-lander check e1f6b07a: 59580 passed, one NEW failure in the known sudo-ledger flake sase-1oy (+1 already recorded).
All five seed tasks (sase-1os, sase-12v, sase-1mv, sase-120, sase-1cc) were closed as done with commit and test evidence. sase-12v notes that the historical traceback is unavailable.

INTEGRATE. I reviewed about 100 non-epic commits since fd8882c6af:
- Planner prompt-archive enqueue/restore/scope repair (9409312d1e, f1dcab6dae, 4900d9a0f3) go through the protected prompt_archive publish path. 30e012baaa reuses protection verdicts by digest.
- Background publication (4356cffaa1, e69360f49d, 6d615680b8) and 86bec79ca4 (state-refresh hardening) were already integrated and re-audited by the sub-landers.
- Staged-handoff and gate commits (406c57f126, 9c17b8454b, 17d8fe5937, a19243cdf6, 71827cfecc) write receipt outcomes, not new done.json outcomes, so they don't overlap publication.
- The wait-target changes still pass the waiter-recovery regressions.
No duplication or conflict, and nothing further to integrate.

FOLLOW-UP TRIAGE:
- Stale tests/test_core_finalizer_handoff.py contract-manifest row: proposed on .1 #2, .3 #1 and .4 #2, raised as discovered issues in epic notes #1, #2 and #5. DECLINED; 8f982c8ae9 already removed the row, and test_contract_manifest passes.
- Miniature scoped-repo helper copy (epic notes #3, #4, #5): this was caused by the epic (.3). DECLINED as already fixed by 86bec79ca4; 5/5 scoped integration nodes pass.
- Kinds for the agent/sync:state_after and state_limit completion slots (epic note #6): epic-caused. DECLINED as fixed by 86bec79ca4; kind coverage passes.
- Nested-epic follow-ups were already triaged by the sase-1pu.5.1 and sase-1pu.5.1.5 landers: phase .5.1.2 #1 fixed by 86bec79ca4; .5.1.3 #1 and .5.1.4 #2 declined as historical verification debt; epic .5.1 #1 addressed by cf68c745f1 and sase-1q1; .5.1.5.1 #1 fixed by sase-core dc119c0b; .5.1.5.2 #1 counted as +1 on sase-19m.
No new task beads were warranted. Epic note #7 (backlog-continuation input) is consumed by this landing's continuation step.

epic-symbols sase-1pu: none.

[2026-11-01T19:31:31Z · sase-1pu.land] BACKLOG CONTINUATION (sase-1pu.land, after close): re-listed 388 non-closed task beads and closed sase-rh as superseded by canonical sase-o7, with evid

… and 663 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1pu.1](sase-1pu.1.md) | Scan and safely recover prompt migrations into the agents sidecar (sase-1os) | ✓ closed | medium | 2026-10-29 | 1 | 1 |
| [sase-1pu.2](sase-1pu.2.md) | Keep long-waiting bead agents alive when their dependency wakes (sase-12v) | ✓ closed | large | 2026-10-29 | 1 | 1 |
| [sase-1pu.3](sase-1pu.3.md) | Select agent-artifact marker audits for marker-writer changes (sase-1mv) | ✓ closed | medium | 2026-10-29 | 1 | 1 |
| [sase-1pu.4](sase-1pu.4.md) | Remove the full-check timeout for the empty-home SDD identity test (sase-120) | ✓ closed | large | 2026-10-29 | 1 | 1 |
| [sase-1pu.5](sase-1pu.5.md) | Publish terminal agent-run state instead of leaving thousands of rows active (sase-1cc) | ✓ closed | large | 2026-10-29 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1pu: Task backlog epic 3: publication safety, handoffs, check coverage, and state freshness [closed]"]
    n1["sase-1pu.1: Scan and safely recover prompt migrations into the agents sidecar (sase-1os) [closed]"]
    n2["sase-1pu.2: Keep long-waiting bead agents alive when their dependency wakes (sase-12v) [closed]"]
    n3["sase-1pu.3: Select agent-artifact marker audits for marker-writer changes (sase-1mv) [closed]"]
    n4["sase-1pu.4: Remove the full-check timeout for the empty-home SDD identity test (sase-120) [closed]"]
    n5["sase-1pu.5: Publish terminal agent-run state instead of leaving thousands of rows active (sase-1cc) [closed]"]
    n6["sase-1pu.5.1: Published agent run state convergence [closed]"]
    n7["sase-1pu.5.1.1: Define shared terminal-state evidence and reconciliation rules [closed]"]
    n8["sase-1pu.5.1.2: Preserve terminal state in every existing hood publisher [closed]"]
    n9["sase-1pu.5.1.3: Add bounded report-and-apply repair for already-published runs [closed]"]
    n10["sase-1pu.5.1.4: Schedule bounded reconciliation and document owner-local backfill [closed]"]
    n11["sase-1pu.5.1.5: Finish exact evidence and bounded published-state repair [closed]"]
    n12["sase-1pu.5.1.5.1: Complete raw-evidence and bounded-discovery contracts in Rust [closed]"]
    n13["sase-1pu.5.1.5.2: Integrate exact evidence, honest repair progress, and current publishers [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n5 --> n6
    n6 --> n7
    n6 --> n8
    n6 --> n9
    n6 --> n10
    n6 --> n11
    n11 --> n12
    n11 --> n13
    n7 -.-> n8
    n8 -.-> n9
    n9 -.-> n10
    n12 -.-> n13
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1pu.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pu.1/README.md) | [sase-1pu.1](sase-1pu.1.md) | 1 |
| [bbugyi200.athena.sase-1pu.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pu.2.md) | [sase-1pu.2](sase-1pu.2.md) | 1 |
| [bbugyi200.athena.sase-1pu.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pu.3.md) | [sase-1pu.3](sase-1pu.3.md) | 1 |
| [bbugyi200.athena.sase-1pu.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pu.4.md) | [sase-1pu.4](sase-1pu.4.md) | 1 |
| [bbugyi200.athena.sase-1pu.5.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pu.5.1.1.md) | [sase-1pu.5.1.1](sase-1pu.5.1.1.md) | 1 |
| [bbugyi200.athena.sase-1pu.5.1.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pu.5.1.2.md) | [sase-1pu.5.1.2](sase-1pu.5.1.2.md) | 1 |
| [bbugyi200.athena.sase-1pu.5.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pu.5.1.3.md) | [sase-1pu.5.1.3](sase-1pu.5.1.3.md) | 1 |
| [bbugyi200.athena.sase-1pu.5.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pu.5.1.4.md) | [sase-1pu.5.1.4](sase-1pu.5.1.4.md) | 1 |
| [bbugyi200.athena.sase-1pu.5.1.5.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pu.5.1.5.1/README.md) | [sase-1pu.5.1.5.1](sase-1pu.5.1.5.1.md) | 1 |
| [bbugyi200.athena.sase-1pu.5.1.5.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pu.5.1.5.2/README.md) | [sase-1pu.5.1.5.2](sase-1pu.5.1.5.2.md) | 1 |
| [bbugyi200.athena.sase-1pu.5.1.5.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pu.5.1.5.land.md) | [sase-1pu.5.1.5](sase-1pu.5.1.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`fd8882c`](https://github.com/sase-org/sase/commit/fd8882c6af267424c4f3e1e131634264a2b59b74) | feat(scope): select marker audits for marker-writer changes | [sase-1pu.3](sase-1pu.3.md) | 2026-10-29 20:39:45 EDT |
| sase | [`81fdd68`](https://github.com/sase-org/sase/commit/81fdd689fbf6649ad599b5843be674fdcfcf01ae) | fix(agents-sync): scan prompt migrations before sidecar publication | [sase-1pu.1](sase-1pu.1.md) | 2026-10-29 21:00:25 EDT |
| sase | [`188073f`](https://github.com/sase-org/sase/commit/188073fe063976592272847ff383578229d1aabf) | test(axe): cover waiter name recovery after refresh | [sase-1pu.2](sase-1pu.2.md) | 2026-10-29 21:24:01 EDT |
| sase-core | [`sase-core@7de361c`](https://github.com/sase-org/sase-core/commit/7de361cca59157729d9f9c33d2895000eb37bc75) | feat(agent-run-state): add shared reconciliation policy and bindings | [sase-1pu.5.1.1](sase-1pu.5.1.1.md) | 2026-10-29 22:07:40 EDT |
| sase | [`5437e0b`](https://github.com/sase-org/sase/commit/5437e0baaa60ab862ac7810a79ab776d74e3a93f) | test(sdd): isolate empty-home git identity nested pytest | [sase-1pu.4](sase-1pu.4.md) | 2026-10-29 22:24:48 EDT |
| sase | [`1d1c462`](https://github.com/sase-org/sase/commit/1d1c46262ac1a51b86af68d3dbc9cbb932e5a941) | feat(agents-sync): preserve terminal run state in hood publishers | [sase-1pu.5.1.2](sase-1pu.5.1.2.md) | 2026-10-30 00:09:44 EDT |
| sase | [`5c14ac6`](https://github.com/sase-org/sase/commit/5c14ac6a54abce25f040ad491d817aaef9aec495) | feat(agents-sync): add bounded report-and-apply repair for published run states | [sase-1pu.5.1.3](sase-1pu.5.1.3.md) | 2026-10-30 03:00:33 EDT |
| sase | [`b161834`](https://github.com/sase-org/sase/commit/b1618348d44078a3d5f8ee52ff7d4cc0b70f441d) | feat(agents-sync): schedule bounded reconciliation and document owner-local backfill | [sase-1pu.5.1.4](sase-1pu.5.1.4.md) | 2026-10-30 06:04:22 EDT |
| sase-core | [`sase-core@dc5383f`](https://github.com/sase-org/sase-core/commit/dc5383f6cb3008b2b6dc935b13afba5679d17787) | feat(agent-run-state): classify raw evidence and bound hood discovery | [sase-1pu.5.1.5.1](sase-1pu.5.1.5.1.md) | 2026-11-01 10:46:47 EST |
| sase | [`a0b00da`](https://github.com/sase-org/sase/commit/a0b00da79be776c4c1632b692f613e3f6bf31927) | feat(agents-sync): bound published-state repair to exact-run observations | [sase-1pu.5.1.5.2](sase-1pu.5.1.5.2.md) | 2026-11-01 12:35:00 EST |
| sase | [`0547d23`](https://github.com/sase-org/sase/commit/0547d23ce368aa28e6c028a0335169fd8019d82d) | fix(agents-sync): bound exact-run identity and repair deadlines | [sase-1pu.5.1.5](sase-1pu.5.1.5.md) | 2026-11-01 14:16:33 EST |
| sase--plans | [`sase--plans@496cfdf`](https://github.com/sase-org/sase--plans/commit/496cfdfb636bdc41353cb305e2f6b6f7e7d3b4d7) | chore(plans): mark published-state repair plans done | [sase-1pu.5.1.5](sase-1pu.5.1.5.md) | 2026-11-01 14:18:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:162][1] | Parent epic of sase-1pu.5.1, needed to compare scope against sase-1pt | 1 |
| read-by | [agent:research.30.cdx][2] | Audit third cleanup round and its predecessor | 1 |
| read-by | [agent:research.30.cld][3] | research: analyze task-bead cleanup epic chain (epic 3) | 1 |
| read-by | [agent:research.30.final][4] | Verify epic chain timeline, notes, and decisions for lead consolidation of retrospective | 1 |
| read-by | [agent:research.30.gem][5] | Understand epic 3 landing and notes | 1 |
| read-by | [agent:research.30.grk][6] | Need epic 3 outcomes, land notes, and chain-continuation evidence | 1 |
| read-by | [agent:research.30.mus][7] | researching 5-batch task bead cleanup epic chain | 2 |
| read-by | [agent:sase-1ou.6.land--3][8] | Confirm the existing next backlog epic and continuation before normal finalization | 2 |
| read-by | [agent:sase-1pj.4.1.land][9] | Check sase-1pu notes for existing DISCOVERED ISSUE on the scoped-integration fixture failure | 2 |
| read-by | [agent:sase-1pt.9.1][10] | Identify whether the clean-base agent-sync completion gaps belong to an active epic | 1 |
| read-by | [agent:sase-1pu.1][11] | Need parent epic DECISIONS and phase list | 1 |
| read-by | [agent:sase-1pu.3--1][12] | land agent verdict context | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.162/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.gem/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.grk/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.mus/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.4.1.land/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pt.9.1/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pu.1/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pu.3.md

<!-- sase:referenced-by:end -->
