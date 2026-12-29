# Bead: sase-264.1.2 — Freeze the 0.20.0 candidate and rehearse it

[Bead Pages](../README.md) / [sase-264.1](sase-264.1.md) / sase-264.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-264.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-264.plan.md) · **Assignee:** `sase-264.1.2` · **Size:** medium
**Created:** 2026-12-27 19:04:20 EST · **Closed:** 2026-12-28 16:40:55 EST
**Plan:** [202612/release\_train\_frozen\_commit.md](https://github.com/sase-org/sase--plans/blob/main/202612/release_train_frozen_commit.md)

## Description

rehearse: pick the commit, gate the steward pause and branch push, then rehearse until qualify and exercise are green. No commit: the approved gate pushes the branch and the rest is CI.

## Notes

[2026-12-28T02:53:34Z · sase-264.1.2] Pre-freeze evidence (option 2, newest_commits=leave_out). Fetched master c3bc6d61d412d185af52f2585c02620c602fadb3 and PR 327 head 9f66a97f8dcc24f03cbb2cbb0236e55c3bd11c58. The PR lacks the landed confirmation repair. In a detached scratch clone I cherry-picked the repair c3bc6d61d412d185af52f2585c02620c602fadb3 without committing onto 11db3e2829039e0d4f80e031d7e26363bd173897. Tested Git tree 3b860f09b6bc20768e39f22198dd1c7253fc8ae2, frozen merge base 314a642d83d7a2948a15c458220be87be8a093cd. At selection master had 10 commits after the base including the repair, so 9 changes were left out. Only release.yml and its workflow tests differ from 11db3e2829 and both match the landed repair. Version 0.20.0 pins sase-core-rs 0.47.4. release_candidate containment (local Git) returned ahead for pin 11490581e77942a39aadd3d8d6a427591a9eb545 in v0.47.4, peeled tag 0332f49488caa757472769c51e2c6b99a82e06f3 matches origin. release_candidate core-files found 5 public files and passed the uv.lock check. The development Rust extension failed to import on first setup, so I used the actual PyPI 0.47.4 wheel in the disposable checkout. All 37 tests in tests/test_github_actions_release.py, actionlint on release.yml and git diff --cached --check passed. No existing freeze gate, branch, tag, PyPI version or rehearsal on release/v0.20.0. The steward was active. Awaiting the freeze gate, no GitHub changes yet.

[2026-12-28T03:17:05Z · sase-264.1.2--1] Bryan approved freeze in gate custom-52f99b59-26fc-4daf-9516-ca8de824bf0a at 2026-12-28T03:02:17Z. Confirmed release-steward.yml is disabled_manually. Fetched refs/heads/release/v0.20.0 at full SHA 62c0c245fc0e9b23b31a3daee164485111465c51, matching the tested tree 3b860f09b6bc20768e39f22198dd1c7253fc8ae2, sole parent 11db3e2829039e0d4f80e031d7e26363bd173897, and frozen merge base 314a642d83d7a2948a15c458220be87be8a093cd with origin/master c3bc6d61d412d185af52f2585c02620c602fadb3. pyproject.toml confirms sase 0.20.0 and sase-core-rs==0.47.4. Gate returned publisher=unchecked for the PyPI trusted publisher (sase-org/sase, release.yml, pypi environment). Approval covers freeze and rehearsal only.

[2026-12-28T03:17:42Z · sase-264.1.2--1] No matching release.yml dispatch existed for the branch and SHA. Started mode=rehearse on release/v0.20.0 without overrides or probes at 2026-12-28T03:17:25Z. Attempt 1 at https://github.com/sase-org/sase/actions/runs/52215736176 was queued. GitHub verified workflow_dispatch for .github/workflows/release.yml on release/v0.20.0 with head_sha and head_commit.id both 62c0c245fc0e9b23b31a3daee164485111465c51. Pending individual qualify and exercise results.

[2026-12-28T05:39:24Z · sase-264.1.2--2] Rehearsal https://github.com/sase-org/sase/actions/runs/52215736176/attempts/1 (release.yml, identity log MODE=rehearse, release/v0.20.0) completed on 62c0c245fc0e9b23b31a3daee164485111465c51, verified against the run, attempt jobs and live branch. Steward still disabled_manually. Attempt 1 qualify FAILURE https://github.com/sase-org/sase/actions/runs/52215736176/job/161522531976 reported QUALIFY_RED(test (3.12):harness). Coverage job https://github.com/sase-org/sase/actions/runs/52215736176/job/161475305644 exceeded 2h at 99%. Pytest printed one F at 44% but no failure summary or name before cancellation. Python 3.13, 3.14 and advisory visual-test passed. Attempt 1 exercise FAILURE https://github.com/sase-org/sase/actions/runs/52215736176/job/161476662484 reported EXERCISE_RED(macos) for missing wheel and sdist evidence. GitHub annotations on https://github.com/sase-org/sase/actions/runs/52215736176/job/161470711548 and https://github.com/sase-org/sase/actions/runs/52215736176/job/161470711463 confirm neither acquired a hosted runner due to macOS arm64 capacity. Both Ubuntu install tests, identity and build passed. Verify-only publish correctly refused the missing or red evidence. Failures confined to test jobs and their dependent verdicts, no confirmed candidate defect. Use the single failed-jobs retry.

[2026-12-28T05:39:54Z · sase-264.1.2--2] Requested the single failed-jobs-only rerun of the mode=rehearse workflow. GitHub confirmed attempt 2 https://github.com/sase-org/sase/actions/runs/52215736176/attempts/2 started 2026-12-28T05:39:37Z, release.yml workflow_dispatch on release/v0.20.0, head_sha and head_commit.id 62c0c245fc0e9b23b31a3daee164485111465c51. Confirmed the same SHA on the queued Python 3.12 test https://github.com/sase-org/sase/actions/runs/52215736176/job/161525797481 and the macOS sdist and wheel tests https://github.com/sase-org/sase/actions/runs/52215736176/job/161525793712 and https://github.com/sase-org/sase/actions/runs/52215736176/job/161525794233. Awaiting the individual qualify and exercise conclusions. PyPI publisher remains unchecked.

[2026-12-28T07:47:51Z · sase-264.1.2--3] Verified the single failed-jobs retry https://github.com/sase-org/sase/actions/runs/52215736176/attempts/2 (mode=rehearse, release.yml, release/v0.20.0, core 0.47.4). Live branch, run head_sha, head_commit.id and all 52 job rows across attempts 1 and 2 match 62c0c245fc0e9b23b31a3daee164485111465c51. Both verdicts failed in attempt 1 (note 4). Latest individual results on attempt 2 after completion at 07:41:34Z on Dec 28:
• exercise SUCCESS https://github.com/sase-org/sase/actions/runs/52215736176/job/161526808108 with 4/4 legs green, including recovered macOS sdist and wheel jobs 161525793712 and 161525794233.
• qualify FAILURE https://github.com/sase-org/sase/actions/runs/52215736176/job/161578067532. Python 3.12 coverage https://github.com/sase-org/sase/actions/runs/52215736176/job/161525797481 again exceeded GitHub's 2h maximum at 99%. Output contained 71,928 progress markers out of 72,044 collected (144 skips, no F). Attempt 1 reached 72,000 with a single unidentifiable F. Both jobs were still progressing at cancellation. Neither produced a complete pytest session. The qualification report https://github.com/sase-org/sase/actions/runs/52215736176/artifacts/18031677057 classifies the timeout as harness, identifies no failing test and refuses attempt 2 because the first failure was not test-only.
The watch exit 0, aggregate cancelled and green advisory visual-test do not change the verdict. There is no identified repeated known flaky test. The unsharded release coverage job exhausted its 120-minute budget twice. Take the repair and re-freeze path, no further rerun of 52215736176. Steward verified disabled_manually. PyPI trusted publisher still unchecked.

[2026-12-28T07:48:27Z · sase-264.1.2--3] PROPOSED FOLLOW-UP: Test failed-jobs-only reruns against the GitHub API shape observed here before relying on them to recover a future test-only red. In run 52215736176 GitHub gave the carried successful lint, Python 3.13 and 3.14 jobs new attempt-2 IDs but preserved attempt-1 start and finish times, runner names and artifacts. All three finished before 05:39:37Z when attempt 2 began. tools/collect_qualification_jobs only carries absent rows, so qualify recorded zero carried jobs, flagged successful blockers as rerun and reported three missing uploads. Verify-only https://github.com/sase-org/sase/actions/runs/52215736176/job/161578399154 also reported incomplete exercise history. The first red exercise observation did not upload, and the upload name is not attempt-scoped. Preserve strict proof of job identity and history. None of this makes a timeout eligible for a retry or a release. The repair for this candidate targets the original two-hour deadline, leaving all evidence checks intact.

[2026-12-28T07:51:36Z · sase-264.1.2--3] Prepared the two-file timeout repair locally on master 8f5ff0232a1f21ed69314af3b6f37761f08d4b7b. Only caller-job=qualify-ci and Python 3.12 get 150 minutes (25% headroom past both cutoffs). Other matrix jobs retain 120 minutes and all test, evidence, release and publish predicates stay intact. Diff SHA-256 (git diff --no-color --binary HEAD) 9178b3026b0845af503919ce127f4b03adc5090686df8915526318188d0f6462. Applied that exact diff without a commit on detached 62c0c245fc0e9b23b31a3daee164485111465c51, base 314a642d83d7a2948a15c458220be87be8a093cd. Proposed release/v0.20.0-2 Git tree bf0fec1d50d5fb5877187ecbe645924d2794a155. With the published core 0.47.4 wheel, 90 tests passed in tests/test_github_actions_ci_workflow.py and tests/test_github_actions_release.py on that tree. git diff --cached --check and actionlint -shellcheck= passed. Default actionlint reports the same two SC2086 findings at ci.yml:238 in the original and patched workflow. Local master check run 56829ea9191d4e3f6fe97e9751f568b6 pending. No remote change or new freeze. Require approval before any GitHub write beyond rehearsal.

[2026-12-28T08:07:00Z · sase-264.1.2--3] Local verification update. Run 56829ea9191d4e3f6fe97e9751f568b6 restored the missing development Rust extension. It stopped at Symvision after master advanced and removed an expired whitelist entry. Fast-forwarded the local checkout to b8077c8fa2c6d36e7466f130653454c3e6848c5b, preserving the exact repair digest and both source file preimages. just fmt passed, git diff --check passed and all 90 CI/release workflow tests passed here too. Exercised the timeout expression with all nine caller/version combinations. Only qualify-ci 3.12 receives 150 minutes. Standalone Symvision then found six missing external references in the old linked sase-bob checkout. Refreshed that checkout via sase repo open and confirmed all six consumers in src/bob_sase/sase_api.py at a6e5caa. Verification needs another check. The new core identity selects all 6,577 test files. Still no push, tag, PR change, publication or settings change.

[2026-12-28T09:08:34Z · sase-264.1.2--4] Verification for the two-file master repair. Monitor mwgmp97cmqpv, tool run 4a56d02985212b4244c36214d196f331, just check exited 1. All 20 non-test stages passed, including epic-symbol freshness and Symvision. The full Python 3.14 suit

… and 25707 more characters

## Dependencies

- **Depends on:** [sase-264.1.1](sase-264.1.1.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-264.1.3](sase-264.1.3.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-264.1.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-264.1.2.md) | [sase-264.1.2](sase-264.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cb5a370`](https://github.com/sase-org/sase/commit/cb5a3708e2961216fbb80388ee4f5a6c1039412e) | fix(ci): allow 150 minutes for Python 3.12 release coverage | [sase-264.1.2](sase-264.1.2.md) | 2026-12-28 09:38:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.7.1.8][1] | Find any tracking task for the same queued_model_alias marker audit failure before recording the clean-base reproduction | 1 |
| read-by | [agent:sase-264.1.2--5][2] | Check the assigned rehearsal scope, governing decisions, and prior verification notes after Bryan approved the master fix. | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.8/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-264.1.2.md

<!-- sase:referenced-by:end -->
