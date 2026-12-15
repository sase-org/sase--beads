# Bead: sase-1pi.1 — sase-core master CI passes on macOS, and a core containing the fix publishes

[Bead Pages](../README.md) / [sase-1pi](README.md) / sase-1pi.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.15m](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.15m.md) · **Assignee:** `sase-1pi.1` · **Size:** medium
**Created:** 2026-10-28 20:07:12 EDT
**Plan:** [202610/unblock\_e2\_core\_release\_flow.md](https://github.com/sase-org/sase--plans/blob/main/202610/unblock_e2_core_release_flow.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1pl][1] | In-progress core-green phase; its note #2 recorded this Ubuntu failure on 0fd85e4a as a proposed follow-up |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1pl/README.md

<!-- sase:links:end -->

## Description

macos-core: find why wal_mode_probe_consumes_conversion_budget spends 750 ms to 1.2 s of a 250 ms budget on macos-latest. Fix the product if it overshoots its wall-clock budget, or fix the oracle if the overshoot is outside the budget's control, without loosening the bound. Prove that master CI is green on both OSes and that a merge-capable cut publishes a complete core after the fix.

## Notes

[2026-10-29T00:46:11Z · sase-1pi.1] LOCAL FIX CHECKPOINT (2026-10-29 UTC): GitHub CI run 40726794062 reproduced the existing macOS failure at 961.12475ms for a 250ms budget; Ubuntu passed. The Mac host was unreachable. Replaced SQLite nominal busy_timeout waits with a per-connection busy handler using the operation’s absolute Instant deadline for WAL setup and store reads/writes. Added a deterministic simulated scheduler-oversleep test and routed wal_mode_probe_consumes_conversion_budget through with_write_store. just fmt passed. sase tool run check ff5b0cd52a33355cb6323e2456608053 passed: 5549 core tests, 405 gateway tests, 360 macro-LSP tests, and all remaining suites; the two affected tests passed. This is local-only evidence; the change still needs the host commit, green master ci.yml on both OSes, and the next scheduled release-plz cut to publish a complete core. Follow core_cut=wait; do not dispatch a cut.

[2026-10-29T01:48:51Z · sase-1pi.1] PROPOSED FOLLOW-UP: Investigate intermittent bead-cache parity assertion in sase-core CI — run https://github.com/sase-org/sase-core/actions/runs/40797498289 at 0fd85e4ab6e61ab0aec9be6b85cdb0026e71816c passed the macOS job and both WAL deadline tests, but Ubuntu failed bead_read_model_parity::concurrent_readers_see_consistent_snapshots at integration/bead_read_model_parity.rs:934 (cache is stale: the next read rebuilds). Ubuntu passed in successor master run 40800810108 at 95dc0c10db564ad31bc7e63761dd4a6fab4f40e3; the intervening diff only changes release_steward files, with identical cache code/test. Search found related closed phase sase-1io.7.1 (concurrent read-model cache safety), but no exact cache-is-stale task match. This is separate from the repaired ToolRun connection budget; no new bead created.

[2026-10-29T01:48:57Z · sase-1pi.1] LIVE-PROOF CHECKPOINT (2026-10-29 UTC): Prior work landed as sase-core 0fd85e4ab6e61ab0aec9be6b85cdb0026e71816c, an ancestor of origin/master 95dc0c10db564ad31bc7e63761dd4a6fab4f40e3. Reviewed the committed fix: the busy handler uses one absolute Instant deadline, keeps the deterministic oversleep test and the 425ms assertion, and preserves the owed WAL-conversion attempt from preceding df14e8f4. Run 40797498289 proved macOS green; Ubuntu had the separate cache assertion recorded above. Current master CI 40800810108 has green Ubuntu, import smoke and workflow scripts; macOS is still running. Latest published release remains v0.43.0, which predates the fix. Approved core_cut=wait remains final: no release dispatch, manual merge, pin, setting or memory changes. Both checkouts are clean; lint_and_test read, no new file changes requiring checks, and epic-symbols is empty. Remaining scope is bounded CI/publication evidence, not an oversized coding remainder, so no child epic is needed. Hand the current CI run to a 3h SASE monitor, then monitor the next scheduled merge-capable cut with a 36h deadline. Accept only green CI on both OSes and a complete published core containing 0fd85e4a; record version and peeled tag SHA here and on sase-1oe.4 (fixing its note #3), rerun epic-symbols, and close only sase-1pi.1.

[2026-10-29T02:10:38Z · sase-1pi.1--1] GREEN MASTER CI (2026-10-29 UTC): https://github.com/sase-org/sase-core/actions/runs/40800810108 completed successfully at 95dc0c10db564ad31bc7e63761dd4a6fab4f40e3, a verified descendant of deadline fix 0fd85e4ab6e61ab0aec9be6b85cdb0026e71816c. All four jobs succeeded: Ubuntu cargo fmt/clippy/test (job 123208213719), macOS cargo fmt/clippy/test (job 123208213744, completed 02:01:28Z), maturin build/import smoke, and release workflow scripts. The prior macOS success at the fix itself remains run 40797498289. Latest published core is still v0.43.0, published 2026-10-27T13:47:53Z, so the publication condition remains unmet. Approved core_cut=wait: handing the next scheduled daily merge-capable release-plz run to a zero-weight monitor with an explicit 36h deadline; push/heal runs with Merge release PR skipped are excluded. The continuation must verify merge and containing complete publication, record version/tag SHA and PyPI file completeness, annotate sase-1oe.4 note #3 as fixed, then check epic-symbols and close only this phase. On another cut failure, record its CORE_CUT_RED evidence as PROPOSED FOLLOW-UP and keep this phase incomplete. No file, pin, setting or memory changes; both checkouts clean and lint_and_test read. Remaining work is external release proof only.

[2026-10-29T15:28:31Z · sase-1pi.1--2] MERGED RELEASE CHECKPOINT (2026-10-29 UTC): Monitor kejtvbtnb5m1 completed successfully. Scheduled daily cut https://github.com/sase-org/sase-core/actions/runs/40893378499 executed Merge release PR (job 123516274089); its log reports merged release PR #340 at 15:18:38Z. PR metadata independently confirms #340 (chore: release v0.43.1) merged at 15:18:35Z as bc6bcccbad5db4f9052d49e1ce35b633b97d8333. Fetched tags in the opened sase-core checkout: v0.43.1 peels to that same SHA and git merge-base --is-ancestor 0fd85e4ab6e61ab0aec9be6b85cdb0026e71816c v0.43.1 exits 0. Rechecked master CI 40800810108: all four jobs passed, including Ubuntu 123208213719 and macOS 123208213744. Publication is NOT complete yet: the resulting push run https://github.com/sase-org/sase-core/actions/runs/40900244522 is building wheels, and https://pypi.org/pypi/sase-core-rs/0.43.1/json returns 404. The release-plz.yml EXPECTED_DIST_SUFFIXES contract at v0.43.1 requires manylinux_2_28_x86_64.whl, manylinux_2_28_aarch64.whl, universal2.whl, win_amd64.whl and .tar.gz. Hand publication to a zero-weight SASE monitor with an explicit 6h deadline, requiring green publication and all five non-yanked PyPI suffixes. Phase stays in progress until that evidence is complete; then annotate sase-1oe.4 note #3 as fixed with commit/version/tag SHA, check epic-symbols and close ONLY sase-1pi.1. No manual dispatch, merge, pin, setting, memory or tracked-file changes; both checkouts clean and lint_and_test read. Remaining scope is bounded external publication evidence.

[2026-10-29T16:35:09Z · sase-1pi.1--3] PROPOSED FOLLOW-UP: sase-core v0.43.1 publication is blocked by the macOS universal2 wheel job exceeding its 45-minute execution limit. Monitor h9gkscmsbhjd exited 1 after publication run https://github.com/sase-org/sase-core/actions/runs/40900244522 concluded cancelled. Independently inspected job https://github.com/sase-org/sase-core/actions/runs/40900244522/job/123551587630 and its check annotations: "The job has exceeded the maximum execution time of 45m0s" and "The operation was canceled." The job started at 2026-10-29T15:37:24Z; Build wheel was cancelled at 16:22:24Z. Its log shows the first optimized build finished in 27m 37s at 16:05:49Z, then compilation for x86_64-apple-darwin continued through sase_core_py before cancellation. At v0.43.1, .github/workflows/release-plz.yml line 284 sets timeout-minutes: 45. Linux x86_64, Linux aarch64, Windows x86_64 and sdist succeeded; macOS upload, twine check and publish to PyPI were skipped. No CORE_CUT_RED line appeared in the failed-log output or inspected macOS diagnostics; this is downstream publication failure after a successful merge, not another WAL-budget test failure.

Live verification at 2026-10-29T16:32:01Z: https://pypi.org/pypi/sase-core-rs/0.43.1/json returns HTTP 404. All five EXPECTED_DIST_SUFFIXES from release-plz.yml at this tag remain unpublished: manylinux_2_28_x86_64.whl, manylinux_2_28_aarch64.whl, universal2.whl, win_amd64.whl, and .tar.gz. Same-type and all-type task searches plus the last-week task sweep found no duplicate timeout report. Adjacent ready task sase-14h concerns optional wheel-size/support-matrix decisions, not this timeout, and does not authorize dropping Intel support. Active release epics were reviewed; this phase records the evidence for its land agent to triage, with no new bead or out-of-scope repair.

PHASE STATUS: keep sase-1pi.1 incomplete under the approved macos-core failure stop condition. Reconfirmed all four jobs in master CI https://github.com/sase-org/sase-core/actions/runs/40800810108 succeeded at 95dc0c10db564ad31bc7e63761dd4a6fab4f40e3, including Ubuntu 123208213719 and macOS 123208213744. Scheduled cut https://github.com/sase-org/sase-core/actions/runs/40893378499 and Merge release PR job 123516274089 succeeded; PR #340 merged at 2026-10-29T15:18:35Z. After fetching tags, v0.43.1 still peels to bc6bcccbad5db4f9052d49e1ce35b633b97d8333 and git merge-base --is-ancestor confirms it contains deadline fix 0fd85e4ab6e61ab0aec9be6b85cdb0026e71816c. Publication completeness is the remaining unmet criterion. Do not mark sase-1oe.4 note #3 fully resolved with publication proof yet. No retry/dispatch, merge, pin, setting, memory or tracked-file changes. Both checkouts are clean; lint_and_test.md read, so no new code checks are required. sase bead epic-symbols sase-1pi.1 reports no entries. No phase or ancestor was closed.

[2026-10-29T22:21:37Z · 160--code] - attempt 2 (run 40920471342) was refused by the dist gate because of the maturin 1.16 tag order, a second blocker its notes do not record yet;
- this change fixes that and also raises the macOS timeout, which resolves note #6's proposed follow-up;
- after landing, the next push run publishes 0.43.1 and the daily cut publishes 0.43.2.

[2026-10-30T18:19:34Z · sase-1q2.2--1] sase-1q2.2 core-publish evidence: sase-core-rs 0.43.2 complete on PyPI (tag v0.43.2 object a47dc60f2f178699ce517e41d4ca7af74694e91d peeled to commit 0ec67fdcebccd0154a84168ad54e45e6c5793c1d, contains pin 17e79c8cf5323d2ef4abcadef3bf95aa4e81c24b). Five PyPI files: sase_core_rs-0.43.2-cp312-abi3-manylinux_2_28_x86_64.whl, sase_core_rs-0.43.2-cp312-abi3-manylinux_2_28_aarch64.whl, sase_core_rs-0.43.2-cp312-abi3-macosx_10_12_universal2.macosx_10_12_x86_64.macosx_11_0_arm64.whl, sase_core_rs-0.43.2-cp312-abi3-win_amd64.whl, sase_core_rs-0.43.2.tar.gz.

[2026-11-03T16:23:23Z · sase-1r2.5] TAKEN OVER by sase-1r2.5: no live

… and 74 more characters

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1pi.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pi.1/README.md) | [sase-1pi.1](sase-1pi.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@0fd85e4`](https://github.com/sase-org/sase-core/commit/0fd85e4ab6e61ab0aec9be6b85cdb0026e71816c) | fix(tool-run): enforce SQLite wall-clock busy deadlines | [sase-1pi.1](sase-1pi.1.md) | 2026-10-28 20:58:20 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:17s][1] | Research: determine whether beads stranded by the Nov 1 reboot were ever recovered | 1 |
| read-by | [agent:research.5g.grk][2] | Characterize recurring sase-core CI failures, flake catalog, and current master-red work | 1 |
| read-by | [agent:sase-1pi.1][3] | Confirm local fix checkpoint and current phase state before finalization | 2 |
| read-by | [agent:sase-1q2.2--2][4] | verify notes for core-publish close | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.17s/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5g.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pi.1.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q2.2.md

<!-- sase:referenced-by:end -->
