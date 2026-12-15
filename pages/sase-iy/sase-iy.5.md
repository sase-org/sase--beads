# Bead: sase-iy.5 — Retire the umbrella, close sase-ct, and make the no-+1 instruction reachable

[Bead Pages](../README.md) / [sase-iy](README.md) / sase-iy.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.xb](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.xb/README.md) · **Assignee:** `sase-iy.5` · **Size:** medium
**Created:** 2026-08-10 11:06:02 EDT · **Closed:** 2026-08-11 09:35:53 EDT
**Plan:** [202608/retire\_sase\_ct\_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202608/retire_sase_ct_umbrella.md)

## Description

retire: change /sase_new_task so a retired umbrella routes the next reporter to a node-specific task bead with a RELATED note instead of a +1, run the exit criteria on the combined tree, and close sase-ct with the verbatim reason this plan specifies.

## Notes

[2026-08-10T17:56:20Z · sase-iy.5] Verified retire-phase implementation through commit 8501a19ac and deployed generated skills via sase skill init --force (chezmoi c4759318). Direct ACE checks: just test-visual passed 648/648 with 1 skipped in 322.17s; residue just test-contention node set passed with 0 node failures across 3 repeats in 183.9s; .venv/bin/python tools/check_test_wait_helpers exited 0; just check passed after escalating to the full suite. Not closing sase-ct or this phase yet because explicit retire gates are still red: just check-full full pytest lane passed 28452 tests with 10 skipped but the command exited 1 on test-cost budget regression; just selection-health --fail-on-new-flake judged real post-baseline records and exited 1 on 8 reproducible-flake baseline nodes.

[2026-08-10T17:56:46Z · sase-iy.5] PROPOSED FOLLOW-UP: test-cost budget gate fails after the full suite passes - just check-full on 8501a19ac ran 28452 passed / 10 skipped, then tools/check_test_cost_budgets failed collection, idle, peak RSS, total wall, AcePage enter, and Textual run_test enter budgets; triage current cost-budget baselines or runner attribution under current worker counts.

[2026-08-10T17:56:56Z · sase-iy.5] PROPOSED FOLLOW-UP: flake-baseline gate blocks sase-ct retirement despite direct ACE soaks passing - just selection-health --fail-on-new-flake reports 8 post-baseline nodes, including prompt_glossary, agent_group_revival, contract_manifest, old cost-mode, and vcs_provider; triage fixed historical records versus baseline debt before closing sase-ct.

[2026-08-10T17:57:09Z · sase-iy.5] PROPOSED FOLLOW-UP: reconcile duplicate contract-manifest tasks - current master includes the contract manifest/budget fix, while sase-iu is READY and sase-iv is an OPEN duplicate already noted as superseded by sase-iu; owner or land agent should close/supersede them deliberately.

[2026-08-11T01:09:37Z · sase-j7.5] Current j7.5 retire verification did not close this phase: baseline shrank from 7 entries to 2 retained VCS selector debts; just test-visual passed 652/1 after refreshing the stale Stitches PNG golden; scoped just test-contention passed 0 node failures across 3 repeats; wait-helper audit passed; but just check-full failed the test-cost budget gate and selection-health remains red on existing task beads sase-jb, sase-j6, and sase-jf.

## Dependencies

- **Depends on:** [sase-iy.1](sase-iy.1.md) ✓ · ⧖ 2026-08-10
- **Depends on:** [sase-iy.2](sase-iy.2.md) ✓ · ⧖ 2026-08-10
- **Depends on:** [sase-iy.3](sase-iy.3.md) ✓ · ⧖ 2026-08-10
- **Depends on:** [sase-iy.4](sase-iy.4.md) ✓ · ⧖ 2026-08-10

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-iy.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-iy.5/README.md) | [sase-iy.5](sase-iy.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8501a19`](https://github.com/sase-org/sase/commit/8501a19acfcf7863aa9d7c6e4a322a48c09c0bdf) | fix(skills): route retired umbrella duplicates to new tasks | [sase-iy.5](sase-iy.5.md) | 2026-08-10 13:38:13 EDT |
