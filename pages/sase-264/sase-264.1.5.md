# Bead: sase-264.1.5 — Script the frozen-commit release

[Bead Pages](../README.md) / [sase-264.1](sase-264.1.md) / sase-264.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-264.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-264.plan.md) · **Assignee:** `sase-264.1.5` · **Size:** medium
**Created:** 2026-12-27 19:04:22 EST · **Closed:** 2026-12-29 04:13:05 EST
**Plan:** [202612/release\_train\_frozen\_commit.md](https://github.com/sase-org/sase--plans/blob/main/202612/release_train_frozen_commit.md)

## Description

release-cut: add tools/release_cut (plan, freeze, tag, copy-back, proof), prove it by replaying 0.20.0 in a scratch clone, and rewrite the release train docs around it.

## Notes

[2026-12-29T05:00:49Z · sase-264.1.5] Live proof of tools/release_cut (all commands read-only on GitHub and PyPI; no branch, tag, release or setting changed).

1. Replay of version-back. In a scratch clone at 7c4c9e074f^ (721310ed64), `release_cut copy-back --tag v0.20.0 --execute` changed exactly seven files and left the tree identical to 7c4c9e074f (`git diff --quiet 7c4c9e074f`). All seven SHA-256 digests match. Base and last-release-sha 314a642d83d7a2948a15c458220be87be8a093cd. A second run refuses: "already at 0.20.0".
2. Freeze. `plan --commit 11db3e2829 --pick c3bc6d61d4 --pick cb5a3708e2` rebuilds tree bf0fec1d50d5fb5877187ecbe645924d2794a155, the exact tree that shipped as v0.20.0.
3. Tag. The dry run for 777a4833fd finds rehearsal 52368636033 and refuses for the right reasons: steward active, and tag, GitHub release and PyPI version exist.
4. Proof. `proof --tag v0.20.0 --execute` proved all five claims for 0.20.0 and found release run 52396583858.
5. Plan for the next version. PR 327 still proposes 0.20.0, because publish.yml has not run since 7c4c9e074f landed; plan says so and blocks. With a simulated 0.20.1 release commit on current master in a scratch clone, plan shows 0.20.1 (after 0.20.0), base 81c991868a, 56 unreleased commits, and one real blocker: CORE_LAG(pin=5fecd1333b, core=0.47.4). A sase-core release is needed first.

[2026-12-29T05:00:58Z · sase-264.1.5] PROPOSED FOLLOW-UP: Picked repairs show up twice in release notes — a repair cherry-picked into the frozen commit is newer than last-release-sha, so c3bc6d61d4 and cb5a3708e2 shipped in 0.20.0 and will also be listed in the 0.20.1 notes. The docs say so; the second-release task, which checks that each commit is listed once, should expect it.

[2026-12-29T06:00:38Z · sase-264.1.5] Verified before the final check: 39 release_cut tests pass (every refusal in the plan is covered, using local bare repos and recorded payloads, no network), 204 with the existing release tests. Every lint, docs and validation stage of just check passed when run on its own. The first full run (1bf705a1c59bda03bdf0f4ec5adfb649) stopped at the pyscripts lint because my new files were untracked, so git grep could not see the reference to them; git add -N fixed that. The scoped tests run in the completion monitor. release-train.md, the release.yml header and decisions:frozen-commit-releases are written. No epic symbols.

[2026-12-29T07:10:36Z · sase-264.1.5--1] Final check 7c11a71827dfe6c10ebc54be256b221b: 73066 passed, 3 failed. One was mine: two new contract files put the manifest over its 92-entry cap. Raised to 94 after measuring the whole set (1288 passed, 149.7 s summed over six shards). The other two are load flakes already tracked by sase-1xh and sase-1u9; both passed 4 of 4 isolated runs on the same tree. Re-running just check in a completion monitor.

[2026-12-29T09:10:51Z · sase-264.1.5--2] Final check 529537ea160e1d75e2468ddd6f7551fa: all 21 earlier stages passed; tests 73067 passed, 2 failed (tests are the last stage, so nothing was skipped). Both failures match open beads by exact error text. test_reboot_e2e.py::test_a_cut_off_command_is_handed_over_once[power-cut] hit the .git/config lock error of sase-270 (+1 recorded). test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads kept 1 Macro and 5 InputArg, the sase-20p signature, not the sase-1zq one triage suggested. Each passed 3 of 3 alone on the same tree. No file changed since that check. release_cut tests 39 of 39 and the manifest guard 3 of 3 pass again. Landing by explicit declaration instead of a third full run.

[2026-12-29T09:13:05Z · sase-264.1.5--2] Closed by explicit `sase stitch create -B close` after create_commit landed c07ab403f0 ("feat(release): script the frozen-commit release with release_cut"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-264.1.5` if more work remains.

## Dependencies

- **Depends on:** [sase-264.1.4](sase-264.1.4.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-264.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-264.1.5.md) | [sase-264.1.5](sase-264.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c07ab40`](https://github.com/sase-org/sase/commit/c07ab403f07ad8e0b873b080167e1e90780e7d79) | feat(release): script the frozen-commit release with release\_cut | [sase-264.1.5](sase-264.1.5.md) | 2026-12-29 04:12:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-264.1.5--2][1] | Confirm phase scope before finishing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-264.1.5.md

<!-- sase:referenced-by:end -->
