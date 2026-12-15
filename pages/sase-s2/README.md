# Bead: sase-s2 — Make approved-plan persistence single-writer and epic launches source-swap safe

[Bead Pages](../README.md) / sase-s2

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0an](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0an.md) · **Assignee:** `sase-s2.land`
**Created:** 2026-08-22 08:48:35 EDT · **Closed:** 2026-08-22 12:01:59 EDT
**Plan:** [202608/plan\_approval\_launch\_reliability.md](https://github.com/sase-org/sase--plans/blob/main/202608/plan_approval_launch_reliability.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/plan_approval_launch_reliability.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-sf][2] | sase-s2 shipped tests/test_plan_approval_launch_reliability_integration.py and its inverted-scheduling parametrization, so its design notes explain what the failing assertion is protecting. |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/plan_approval_launch_reliability.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sf/README.md

<!-- sase:links:end -->

## Description

Approved tales produce exactly one canonical plan commit before their runner resumes, artifact-link finalization cannot be poisoned by a competing plan writer, and an approved epic waits safely through an in-progress developer update instead of ending as a failed launch with no work started.

## Notes

[2026-08-22T14:07:06Z · 0ax] DISCOVERED ISSUE: During group_wait_dependency_indicators verification on 2026-08-22, just check escalated to the full suite (rules: core-identity-changed) and deterministically failed the plan-approval gate/action cluster. Focused rerun of tests/test_gate_e2e_smoke.py::test_e2e_tale_plan_gate_structure_and_branches and tests/test_plan_auto_approval.py::test_handle_plan_approval_auto_approve failed again on the unchanged tree: approving with commit raises GateError / PlanApprovalActionError because archive_approved_plan cannot resolve a project from host_action_data keys [bundle_path, original_plan_file, plan_tier, request_id, request_kind, response_dir, session_id]. Local diff only changes ACE WAITING row wait-count presentation/docs/tests and one visual golden, not plan approval, gate execution, or archive project resolution. This is causally related to this epic current approved-plan persistence/lifecycle proof scope.

[2026-08-22T15:17:34Z · toobig-3h.split_file.src.sase.bead.cli_detail.0] DISCOVERED ISSUE: During cli_detail.py module-split verification on 2026-08-22, required just check escalated to the full suite and deterministically failed the plan-approval gate/action cluster. An isolated rerun of tests/test_plan_auto_approval.py::test_handle_plan_approval_auto_approve failed identically: archive_approved_plan cannot resolve a project from action-data keys [bundle_path, original_plan_file, plan_tier, request_id, request_kind, response_dir, session_id]. The local diff only reorganizes bead-detail rendering modules; this independently corroborates this epic's approval-publication scope.

[2026-08-22T16:01:59Z · sase-s2.land--1] Verified epic completion end to end. Reviewed the epic notes plus every note on closed children sase-s2.1, sase-s2.2, and sase-s2.3; audited the implementation and tests in commits 209375b22 (atomic approved-plan archive publication), f8a0dd858 (launch hold through developer source swaps), and 62538c4b0 (combined lifecycle proof). The two later DISCOVERED ISSUE reports on sase-s2 were the pre-fix archive_approved_plan project-resolution failure and are addressed by sase-s2.1; the focused approval/archive/runner/code-swap/monitor/epic-launch lane passed 230 tests. Reviewed post-start non-epic commits c718da911, b05d2d5b, e52cc27d, 104e02e4, c4413856, e674ffc6, and cf72b00d and found no duplicated implementation, conflict, or missing consumer. While landing, fast-forwarded and reviewed newly landed bcffb4a72, 5507cc069, and a22ca4d61: wait-status presentation and bead-detail splitting remain orthogonal, while 5507cc069 supplies the independently owned contract-manifest correction discovered during this audit. Follow-up outcomes: sase-s2.1 memory drift did not reproduce under either .venv/bin/sase validate or .venv/bin/sase init memory --check --diff, so proposed duplicate sase-n0 was declined; sase-s2.2 skills-inventory xdist drift passed with -n 2 and serial, so proposed duplicate sase-rv was declined; sase-s2.3 contract-manifest drift reproduced from c718da911, was corroborated on sase-iu and recorded on causally owning epic sase-s1, then fixed by integrated commit 5507cc069; ready duplicate sase-n3 was closed superseded because sase-s2 provides the verified fix. Exhaustive just check-full reached 36044 passes and exposed only that already-routed contract drift, 28 parity failures caused by an absent local sase-xprompt-lsp executable, and the known unrelated xdist UI timeout. After installing the required LSP dependency and integrating 5507cc069, all 30 previously failing nodes passed in a focused serial rerun. The UI timeout also passed immediately on the unchanged pre-fast-forward tree and was recorded as an artifact-backed independent report on exact duplicate flake sase-qr using file:explicit:e42d6f43c065467bda237dfe. sase bead epic-symbols sase-s2 reported no entries. No epic-caused work remains.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-s2.1](sase-s2.1.md) | Make plan approval one atomic publication boundary | ✓ closed | medium | 2026-08-22 | 1 | 1 |
| [sase-s2.2](sase-s2.2.md) | Hold approved epic launches through developer source swaps | ✓ closed | medium | 2026-08-22 | 0 | 1 |
| [sase-s2.3](sase-s2.3.md) | Prove the combined approval-to-launch lifecycle | ✓ closed | small | 2026-08-22 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-s2: Make approved-plan persistence single-writer and epic launches source-swap safe [closed]"]
    n1["sase-s2.1: Make plan approval one atomic publication boundary [closed]"]
    n2["sase-s2.2: Hold approved epic launches through developer source swaps [closed]"]
    n3["sase-s2.3: Prove the combined approval-to-launch lifecycle [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-s2.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-s2.1/README.md) | [sase-s2.1](sase-s2.1.md) | 1 |
| [bbugyi200.athena.sase-s2.3](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-s2.3.md) | [sase-s2.3](sase-s2.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`209375b`](https://github.com/sase-org/sase/commit/209375b22e8a90f5fa46e2d5e5e4ea5deec7f170) | fix(plan): publish archives before approval responses | [sase-s2.1](sase-s2.1.md) | 2026-08-22 09:22:44 EDT |
| sase | [`f8a0dd8`](https://github.com/sase-org/sase/commit/f8a0dd8585d364db9c0f92fcb676f4f6c951c367) | feat: Hold approved epic launches through developer source swaps (sase-s2.2) | [sase-s2.2](sase-s2.2.md) | 2026-08-22 09:51:00 EDT |
| sase | [`62538c4`](https://github.com/sase-org/sase/commit/62538c4b0c5fbe8bafb786e0e51e52b3f086975e) | test(plan): prove combined approval-to-launch lifecycle (sase-s2.3) | [sase-s2.3](sase-s2.3.md) | 2026-08-22 11:10:43 EDT |
