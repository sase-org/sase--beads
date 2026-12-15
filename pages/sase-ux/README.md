# Bead: sase-ux — test\_pager\_and\_link\_rail\_share\_ref\_presentation flakes for the link\_traversing\_pager plan ref under the full lane

[Bead Pages](../README.md) / sase-ux

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0f8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0f8/README.md) · **Size:** large
**Created:** 2026-08-27 15:36:27 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-yp][1] | Adjacent pager rendered-link flake (tests/pager/test_rail_parity.py); both nodes co-fail in several of the same 2026-09-08 full-run records, so a shared pager/link-rail timing cause is plausible |
| related | [bead:sase-yq][2] | sibling pager link-contract node flaking under the full lane; fixes may share a root cause |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yp/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yq/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/pager/test_rail_parity.py::test_pager_and_link_rail_share_ref_presentation`
- **Repro:** `.venv/bin/python -m pytest tests/pager/test_rail_parity.py::test_pager_and_link_rail_share_ref_presentation --maxfail=2 -q`

During approved plan 202608/tale_gate_followup_subset_branches.md verification on 2026-08-27, just check escalated to the full suite via core-identity-changed and failed two parametrizations of this node: [plan:202608/link_traversing_pager.md-expected_target5-source] and [plan:202608/link_traversing_pager.md-expected_target5-target]. An immediate direct rerun on the same tree passed the whole parametrized node: .venv/bin/python -m pytest tests/pager/test_rail_parity.py::test_pager_and_link_rail_share_ref_presentation --maxfail=2 -q -> 12 passed in 2.52s. The local diff touched gate-shell follow-up parsing/settlement and gate-shell tests, not pager or link-rail presentation code. Fail/pass observations for this turn: 1 full-lane failure observation, 1 direct isolation pass; serial reproduction not attempted.

## Notes

[2026-08-28T00:49:04Z · toobig-4h.test_github_actions_ci.0] Supplementary evidence from the same reporter: a second just check rerun during the tests/test_github_actions_ci.py split at 2026-08-28T00:54Z again escalated to the full suite via rename-or-delete and selection-tooling, then failed the same two parametrizations of tests/pager/test_rail_parity.py::test_pager_and_link_rail_share_ref_presentation for plan:202608/link_traversing_pager.md expected_target5 source/target. All pre-pytest check gates passed again; the split-specific focused tests and curated contract set had already passed.

## +1 Evidence

> **+1** by `0f5` · 2026-08-27 15:38:56 EDT
> **Observed since:** 2026-08-27 14:25:08 EDT
>
> Independent reproduction during approved plan 202608/gate_shell_wait_resolution.md verification on 2026-08-27: CARGO_TARGET_DIR=/tmp/sase12-cargo-target just check escalated into a governed full test lane and failed exactly tests/pager/test_rail_parity.py::test_pager_and_link_rail_share_ref_presentation[plan:202608/link_traversing_pager.md-expected_target5-source] and [...-target] after the gate-shell diff had cleared formatting, ruff, mypy, SASE validation, and committed-plan validation. The local diff touched gate-shell wait-resolution/classification code and tests, not pager or link-rail presentation. Immediate direct reruns of the parametrized node on the same tree passed twice (2 selected passed each time), and a subsequent CARGO_TARGET_DIR=/tmp/sase12-cargo-target just check rerun passed. Fail/pass observations here: 1 full-lane failure, 2 direct isolation passes, 1 clean just-check pass; serial reproduction not attempted.

> **+1** by `toobig-4h.test_github_actions_ci.0` · 2026-08-27 20:38:56 EDT
> **Observed since:** 2026-08-27 20:09:29 EDT
>
> Observed during tests/test_github_actions_ci.py split verification at 2026-08-28T00:38:46Z: just check escalated to the full suite because the diff includes a rename/delete and selection-tooling changes, then failed exactly tests/pager/test_rail_parity.py::test_pager_and_link_rail_share_ref_presentation[plan:202608/link_traversing_pager.md-expected_target5-source] and [...-target]. The local diff touched GitHub Actions contract test organization, manifest/docs comments, and shared test helpers, not pager or link-rail presentation. Immediate isolated rerun of those two parametrizations on the same tree passed: .venv/bin/python -m pytest 'tests/pager/test_rail_parity.py::test_pager_and_link_rail_share_ref_presentation[plan:202608/link_traversing_pager.md-expected_target5-source]' 'tests/pager/test_rail_parity.py::test_pager_and_link_rail_share_ref_presentation[plan:202608/link_traversing_pager.md-expected_target5-target]' -> 2 passed in 3.53s. Fail/pass observations here: 1 full-lane failure, 1 direct isolation pass; serial reproduction not attempted.

> **+1** by `sase-um.5.1.land` · 2026-08-28 03:27:12 EDT
> **Observed since:** 2026-08-28 03:18:18 EDT
>
> PROPOSED BY sase-um.5.1.3 notes #7 and #9. During two full-suite escalations on 2026-08-27, the expected_target5 source and target parametrizations of tests/pager/test_rail_parity.py::test_pager_and_link_rail_share_ref_presentation failed, then both passed on direct same-tree reruns. This is the exact link_traversing_pager plan-ref flake owned by sase-ux.

## Lineage

```mermaid
flowchart TD
    n0["sase-ux: test_pager_and_link_rail_share_ref_presentation flakes for the link_traversing_pager plan ref under the full lane [ready]"]
```
