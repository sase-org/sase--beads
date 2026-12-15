# Bead: sase-1pn — Task-bead backlog epic 2: agent isolation, poisoned slots, close guards, and toolchain drift

[Bead Pages](../README.md) / sase-1pn

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1pm.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pm.land.md) · **Assignee:** `sase-1pn.land`
**Created:** 2026-10-29 10:44:07 EDT · **Closed:** 2026-10-29 19:08:30 EDT
**Plan:** [202610/task\_backlog\_epic\_2.md](https://github.com/sase-org/sase--plans/blob/main/202610/task_backlog_epic_2.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/task_backlog_epic_2.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:fa4e166bf4135802647a61a0 | attached via sase artifact create --bead |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/task_backlog_epic_2.md

<!-- sase:links:end -->

## Description

The five next-costliest open task beads (sase-163, sase-1p9, sase-o7, sase-1cs, sase-vr) are fixed on master and closed. The land agent then proposes the next five-bead backlog epic under the same rules.

## Notes

[2026-10-29T18:23:14Z · sase-1pj.2.1.land] DISCOVERED ISSUE: tests/test_justfile_lint_lint.py::test_fix_routes_generated_docs_to_their_declared_venvs fails deterministically on master d8706bda92 (CalledProcessError: just fix exit 2). Bisected by swapping only the Justfile: passes with the Justfile at 89c40e30b0, fails at 995c451c38 (sase-1pn.4, 'pin dev toolchain versions') and every later commit. Cause: _setup-format-tools now reinstalls unless `ruff --version` prints 'ruff 0.17.3', but the test's fake .venv-format/bin/ruff stub prints nothing, so just fix runs a real 'uv pip install --project ... --group format-tools' inside the tmp dir and fails. Fix: have the test's ruff stub answer --version with the pinned format_tools_ruff_version (or read it from the Justfile). Triaged KNOWN (witness 083fa33bd3309a4e2f78626686a2ce92, no owner) in sase tool run check 7e23cc702c8815786967d2c06541e352. Found by sase-1pj.2.1.land.

[2026-10-29T20:26:43Z · sase-1pn.land] FOLLOW-UP TRIAGE (all phase PROPOSED FOLLOW-UP entries, via /sase_new_task):
- sase-1pn.2 note #2, monitor env scrub: declined a new task because 01dcc2e5f5 already repairs both Popen stubs; the full supervisor and ack files passed in this land audit at 7e562f58f8. Closed existing sase-1pg normally with that evidence.
- sase-1pn.2 note #3, sudo_runner permission_denied_cwd_fails_before_dispatch_when_supported JSON EOF under parallel load and isolated pass: created ready flake sase-1po, size large because the cause is unknown. Related it to sase-15h; did not conflate JSON EOF with proven ETXTBSY or the separate worker.pid flake.
- sase-1pn.3 note #2, stale contract manifest: declined a new task. 01dcc2e5f5 added the two missing rows, but later integration with d97902c0df leaves test_core_finalizer_handoff.py wrongly listed after its deliberate marker removal. The current manifest test fails; repairing this collision remains epic work in the landing tale, not an independent follow-up. Keep test_ratchet_core_window_tool_ref.py.
- sase-1pn.3 note #3, AGY timeout/rate_limited: corroborated exact existing sase-19m (+1 with retained failure evidence and current isolated pass). Pager missing-target notification: created ready flake sase-1pp, large. Custom-gate multiple-groups screen timeout: created ready flake sase-1pq, large. Both causes are unknown; all-status searches and past-week sweep found no duplicate, and active-epic inspection found no proven causal owner.
- sase-1pn.4 note #1, unloaded-session dismissal leaves two members: created ready flake sase-1pr, large, related to sase-1on without claiming the same index defect. Both claim-prepass nodes were corroborated on sase-1oo (+1): retained output shows events=[] and no_claim_reconciliation_candidates while the fixtures patch _scan_claim_artifacts, matching its existing prepass-bypass scope. No duplicate tasks for those nodes.
The lander reran all seven Python follow-up parameterized nodes: 7 passed in 7.93s on 7e562f58f8. A pass alone does not disprove the reported flakes. Failure excerpts and original ToolRun IDs: file:explicit:fa4e166bf4135802647a61a0. The sudo proposal has the durable phase note as evidence. No causal ownership was inferred from topical overlap with sase-j7; its leak mechanism is not established for the new reports.

[2026-10-29T20:26:50Z · sase-1pn.land] LANDING AUDIT / REMAINING WORK: Read every note on sase-1pn and all four children and the approved plan. Read epic commits 995c451c38, 464125cfa6, 8bea2e8414, 01dcc2e5f5, and linked-core 1762b33a (which the primary pin contains). Accepted DECISIONS are implemented: inbound_and_async tool denial plus merged inbound refusal and peer artifact tripwire; quarantine allocator skip and pinned refusal; exact dev/formatter/lock pins. Source grep finds no SASE messaging-socket dependency to break. Reviewed the seven non-epic commits since 995c451c38^ through 7e562f58f8 (prepared carry, custody adoption, questions/pipe staging, finalizer import isolation, Monitoring grouping, and commit/rebase splits). The original epic note #1 Ruff-stub regression is already fixed by 01dcc2e5f5. Focused epic tests: 128 passed in 66.12s. Textual chrome/layout and custom-gate sizing: all 32 passed; Ruff 0.17.3, mypy 2.4.1, Textual 8.0.1. Contract run: 34 passed / 1 failed because d97902c0df intentionally removed the finalizer contract marker while 01dcc2e5f5 restored its manifest entry.
Do not close yet. Remaining bounded tale work: (1) upstream row union blocks same-turn local cleanup: reproduced a temporary remote with an existing audit-1(ResolvedSymbol) row, cloned it and removed the row locally; load_epic_symbol_scan still returns the origin/master row and would refuse closure until the future commit. Use proven baseline-aware local deletions without missing newly landed sibling rows. (2) shared quarantine record validation/upsert/clearing/skip-set decisions still live in Python slot_refusal.py; move those decisions behind a Rust wire/binding, retaining Python host I/O and notifications. (3) reconcile the contract manifest with the intentional finalizer marker removal. The validated medium tale includes this epic closeout and the original mandatory next backlog proposal. sase bead epic-symbols sase-1pn found no entries. Parent read reports parent_id null and no ancestors; sase-1pm is a historical predecessor, not a parent to close. No tracked code files changed in this audit; no just check-full was run. The five original task closures and original carry-forward plan statuses remain in the tale closeout.

[2026-10-29T20:41:16Z · sase-1ou.6.land--2] DISCOVERED ISSUE corroboration from sase-1ou.6.1 note #4, relayed by sase-1ou.6.land--2: current master 2e68053dab still deterministically fails tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection because test_core_finalizer_handoff.py remains in the manifest after d97902c0df deliberately removed its contract marker. Targeted run: 10 passed / 1 manifest failure in 91.93s. This matches your notes #2/#3 and remaining-work tale; no new task. The old phase check d25f8e01bb088e19fb5eee04ec5f2c79 classified its earlier stale manifest FLAKY, but source/history establish this integration issue, not a reason to suppress it.

[2026-10-29T23:08:30Z · sase-1pn.land] LANDING CLOSEOUT

Implemented the remaining bounded work: baseline-aware epic-symbol reconciliation is in the Rust core binding; workspace-slot refusal normalization, upsert, conditional clearing, and skip-set policy are in the Rust binding; Python retains Git/filesystem observations, locks, storage, notifications, and rendering; the stale contract manifest entry was removed while the ratchet-core test remains.

Verification:
- Primary sase tool run check passed: ToolRun 95cc2429d044090509d7d137619d9c36. All lint, SASE validation, committed-plan, docs, and scoped test stages passed; the scoped stage escalated to the full suite and took 108m34s.
- Linked-core sase tool run check passed: ToolRun d2e6c06228ad3b0fe5a3889e0873012d; the workspace ran 5,616 Rust tests plus its remaining test targets.
- Focused Python suite: 88 passed, including epic-symbol close paths, slot refusal, allocation, workspace maintenance, nested preservation, and the contract manifest.
- Focused core tests passed for epic-symbol reconciliation, refusal normalization/upsert/conditional removal, Python binding round trips, and skipped-slot allocation (3 passed).
- just fix in the primary checkout and just fmt in linked sase-core passed.
- sase bead epic-symbols sase-1pn reports no remaining entries.

All five planned task beads are closed with evidence notes: sase-163, sase-1p9, sase-o7, sase-1cs, and sase-vr. The four phase beads were already closed. The live epic has no parent; sase-1pm is its historical predecessor, not a parent to close.

FOLLOW-UP TRIAGE

1. sase-1pn.2 note #2, monitor env scrub: declined a new task because 01dcc2e5f5 already repairs both Popen stubs; the full supervisor and ack files passed in the land audit at 7e562f58f8. Closed existing sase-1pg normally with that evidence.
2. sase-1pn.2 note #3, sudo_runner permission_denied_cwd_fails_before_dispatch_when_supported JSON EOF under parallel load and isolated pass: created ready flake sase-1po, size large because the cause is unknown. Related it to sase-15h; did not conflate JSON EOF with proven ETXTBSY or the separate worker.pid flake.
3. sase-1pn.3 note #2, stale contract manifest: declined a new task. The missing test_core_finalizer_handoff.py entry was removed after its deliberate marker removal; test_ratchet_core_window_tool_ref.py remains. The integration repair belonged to this epic.
4. sase-1pn.3 note #3, AGY timeout/rate_limited: corroborated exact existing sase-19m (+1 with retained failure evidence and current isolated pass). Pager missing-target notification: created ready flake sase-1pp, large. Custom-gate multiple-groups screen timeout: created ready flake sase-1pq, large. Both causes are unknown; all-status searches and the past-week sweep found no duplicate, and active-epic inspection found no proven causal owner.
5. sase-1pn.4 note #1, unloaded-session dismissal leaves two members: created ready flake sase-1pr, large, related to sase-1on without claiming the same index defect. Both claim-prepass nodes were corroborated on sase-1oo (+1): retained output shows events=[] and no_claim_reconciliation_candidates while the fixtures patch _scan_claim_artifacts, matching its existing prepass-bypass scope. No duplicate tasks were found.

The lander reran all seven Python follow-up parameterized nodes: 7 passed in 7.93s on 7e562f58f8. A pass alone does not disprove the reported flakes. Failure excerpts and original ToolRun IDs are retained in file:explicit:fa4e166bf4135802647a61a0. No causal ownership was inferred from topical overlap with sase-j7; its leak mechanism is not established for the new reports.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1pn.1](sase-1pn.1.md) | Refuse cross-session messages into SASE Claude agents (sase-163) | ✓ closed | small | 2026-10-29 | 1 | 1 |
| [sase-1pn.2](sase-1pn.2.md) | Stop a preservation refusal from poisoning its workspace slot (sase-1p9) | ✓ closed | medium | 2026-10-29 | 1 | 2 |
| [sase-1pn.3](sase-1pn.3.md) | Make the epic close guard see upstream --epic-symbol rows (sase-o7) | ✓ closed | medium | 2026-10-29 | 1 | 1 |
| [sase-1pn.4](sase-1pn.4.md) | Make the dev toolchain deterministic across CI and workspaces (sase-1cs, sase-vr) | ✓ closed | medium | 2026-10-29 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1pn: Task-bead backlog epic 2: agent isolation, poisoned slots, close guards, and toolchain drift [closed]"]
    n1["sase-1pn.1: Refuse cross-session messages into SASE Claude agents (sase-163) [closed]"]
    n2["sase-1pn.2: Stop a preservation refusal from poisoning its workspace slot (sase-1p9) [closed]"]
    n3["sase-1pn.3: Make the epic close guard see upstream --epic-symbol rows (sase-o7) [closed]"]
    n4["sase-1pn.4: Make the dev toolchain deterministic across CI and workspaces (sase-1cs, sase-vr) [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1pn.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pn.1/README.md) | [sase-1pn.1](sase-1pn.1.md) | 1 |
| [bbugyi200.athena.sase-1pn.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pn.2/README.md) | [sase-1pn.2](sase-1pn.2.md) | 2 |
| [bbugyi200.athena.sase-1pn.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pn.3.md) | [sase-1pn.3](sase-1pn.3.md) | 1 |
| [bbugyi200.athena.sase-1pn.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pn.4/README.md) | [sase-1pn.4](sase-1pn.4.md) | 1 |
| [bbugyi200.athena.sase-1pn.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pn.land.md) | [sase-1pn](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`995c451`](https://github.com/sase-org/sase/commit/995c451c38eca0befedc61f7e4918b49a6c3d4f4) | chore(deps): pin dev toolchain versions | [sase-1pn.4](sase-1pn.4.md) | 2026-10-29 11:33:31 EDT |
| sase | [`464125c`](https://github.com/sase-org/sase/commit/464125cfa6491523c3297a4584d565490534baa7) | fix(claude): isolate SASE agent sessions | [sase-1pn.1](sase-1pn.1.md) | 2026-10-29 11:55:46 EDT |
| sase | [`8bea2e8`](https://github.com/sase-org/sase/commit/8bea2e84144a1a449b337c725a75b3c1c252cc8a) | feat(bead): include default-branch Justfile epic-symbol rows in close guard | [sase-1pn.3](sase-1pn.3.md) | 2026-10-29 12:26:49 EDT |
| sase-core | [`sase-core@1762b33`](https://github.com/sase-org/sase-core/commit/1762b33a12a9d91841162dde52db5d9e4d429916) | fix(workspace): skip quarantined slots in allocate\_and\_claim | [sase-1pn.2](sase-1pn.2.md) | 2026-10-29 13:20:57 EDT |
| sase | [`01dcc2e`](https://github.com/sase-org/sase/commit/01dcc2e5f5671d351ade5cbac5e5e4c5908c9d86) | fix(workspace): quarantine slots after nested-preservation refusal | [sase-1pn.2](sase-1pn.2.md) | 2026-10-29 15:58:27 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.cdx][1] | Audit second-round closures and historical landing claims | 1 |
| read-by | [agent:research.30.cld][2] | research: analyze task-bead cleanup epic chain (epic 2) | 1 |
| read-by | [agent:research.30.final][3] | Verify epic chain timeline, notes, and decisions for lead consolidation of retrospective | 1 |
| read-by | [agent:research.30.gem][4] | Understand epic 2 landing and notes | 1 |
| read-by | [agent:research.30.grk][5] | Need epic 2 outcomes, land notes, and chain-continuation evidence | 1 |
| read-by | [agent:research.30.mus][6] | researching 5-batch task bead cleanup epic chain | 2 |
| read-by | [agent:sase-1ou.6.land--3][7] | Check exact duplicate and active causal owners for scheduled CI findings | 2 |
| read-by | [agent:sase-1pj.2.1.land][8] | Check whether the epic that caused the Justfile fix-test regression is still active | 2 |
| read-by | [agent:sase-1pn.3--1][9] | check parent epic status | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.gem/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.mus/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.2.1.land/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pn.3.md

<!-- sase:referenced-by:end -->
