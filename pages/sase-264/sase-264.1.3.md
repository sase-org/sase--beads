# Bead: sase-264.1.3 — Tag, publish, and prove 0.20.0

[Bead Pages](../README.md) / [sase-264.1](sase-264.1.md) / sase-264.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-264.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-264.plan.md) · **Assignee:** `sase-264.1.3` · **Size:** medium
**Created:** 2026-12-27 19:04:21 EST · **Closed:** 2026-12-28 20:14:26 EST
**Plan:** [202612/release\_train\_frozen\_commit.md](https://github.com/sase-org/sase--plans/blob/main/202612/release_train_frozen_commit.md)

## Description

publish: gate the tag and publish, watch release.yml through confirm, attach the PyPI proof to sase-264, and gate the steward restart. No commit: it only runs and verifies the release.

## Notes

[2026-12-28T21:51:45Z · sase-264.1.3] Pre-publish verification for sase 0.20.0. Fetched origin/release/v0.20.0-2 at full SHA 777a4833fd7f67a2004a68154485ae00cbede799 (tree bf0fec1d50d5fb5877187ecbe645924d2794a155, sole parent 62c0c245fc0e9b23b31a3daee164485111465c51, frozen merge base 314a642d83d7a2948a15c458220be87be8a093cd with origin/master cfed2bef47f43224fdc373f124316cf27b1098e1). 45 commits landed on master after the frozen base (43 non-equivalent changes left out; both release/CI fixes are included). Frozen candidate confirms sase 0.20.0, sase-core-rs==0.47.4, core pin 11490581e77942a39aadd3d8d6a427591a9eb545, release.yml identical to master, and 991 commits since v0.19.0 (1,466 since v0.18.1). Verified green rehearsal https://github.com/sase-org/sase/actions/runs/52368636033 (attempt 1, exact SHA, qualify 162049393781 and exercise 161981303712 both success). Verified release-steward.yml (390169867) is disabled_manually with no active runs, GitHub pypi environment allows v* tags, tag v0.20.0 and GitHub release v0.20.0 are absent, no release.yml runs exist on v0.20.0, and PyPI returns HTTP 404 for sase 0.20.0 (latest 0.18.1). PyPI trusted publisher remains unchecked from rehearsal (pypi_publisher = not_yet). Staging the manual publish gate now; no GitHub or PyPI changes yet.

[2026-12-28T22:13:05Z · sase-264.1.3--1] Approved publish gate custom-d2d03894-2152-4f46-a6b7-979238e7c6ed answered via TUI at 2026-12-28T22:05:53Z with option=publish, publisher=verified (PyPI trusted publisher for sase-org/sase, release.yml, environment pypi), feedback=(none). Verified live GitHub: refs/tags/v0.20.0 points to 777a4833fd7f67a2004a68154485ae00cbede799 (matches origin/release/v0.20.0-2, tree bf0fec1d50d5fb5877187ecbe645924d2794a155, sole parent 62c0c245fc0e9b23b31a3daee164485111465c51, frozen base 314a642d83d7a2948a15c458220be87be8a093cd, sase 0.20.0, sase-core-rs==0.47.4, core pin 11490581e77942a39aadd3d8d6a427591a9eb545, release.yml identical to workspace); draft release v0.20.0 exists at https://github.com/sase-org/sase/releases/tag/untagged-f8e633f7e44c0a906f4b (id 501536611, draft=true, incomplete-notes preamble present, 0 assets); release-steward.yml (390169867) remains disabled_manually with 0 active runs; PyPI sase==0.20.0 returns HTTP 404.

Initial release.yml run https://github.com/sase-org/sase/actions/runs/52395511537 (attempt 1, workflow_dispatch, mode=release, head_branch=v0.20.0, head_sha=777a4833fd7f67a2004a68154485ae00cbede799, 22:05:53Z-22:09:09Z) completed in failure before sealing or uploading anything:
- identity (162070575635): success (MODE=release, tag peeled to exact SHA, version 0.20.0).
- build (162071648763): failure at 'Read the core completeness set at the pin's tag' — tools/release_candidate core-suffixes hit transient 'HTTP Error 503: Backend.max_conn reached' on https://raw.githubusercontent.com/sase-org/sase-core/v0.47.4/.github/workflows/release-plz.yml (exit 3; same URL returned HTTP 200 immediately after). No manifest sealed, 0 workflow artifacts uploaded, 0 draft release assets stashed.
- stash (162072102398), exercise-legs (162072101759), qualify-prepare (162072102520), qualify-ci (162072102596), publish (162072391484), confirm-install (162072392281), confirm (162072394887): skipped.
- exercise (162072099757) and qualify (162072100909): failure (ran under always(), failed downloading missing candidate-build artifact).

Rejected 'gh run rerun 52395511537 --failed' because tools/_release_qualification.py refuses attempt 2 unless attempt 1 failed solely in collected tests (qualify-ci never ran in attempt 1). Under the publish gate's retry approval at tag v0.20.0, re-verified tag SHA, disabled steward, draft release with 0 assets, PyPI HTTP 404, and raw.githubusercontent.com HTTP 200, then dispatched a fresh mode=release run: https://github.com/sase-org/sase/actions/runs/52396583858 (attempt 1, workflow_dispatch, head_branch=v0.20.0, head_sha=777a4833fd7f67a2004a68154485ae00cbede799, created 2026-12-28T22:12:18Z). Watching run 52396583858 via /sase_monitor (-w 0, 4h timeout).

[2026-12-28T22:13:14Z · sase-264.1.3--1] PROPOSED FOLLOW-UP: Retry transient HTTP errors (408/429/5xx) in tools/release_candidate core-suffixes — release run 52395511537 build job 162071648763 failed on raw.githubusercontent.com HTTP 503 (Backend.max_conn reached) because core-suffixes calls urllib.request.urlopen once without retry/backoff, unlike tools/_release_core.py:fetch_pypi_metadata.

[2026-12-29T01:03:14Z · sase-264.1.3--2] Release run https://github.com/sase-org/sase/actions/runs/52396583858 (attempt 1, mode=release, head_branch=v0.20.0, head_sha=777a4833fd7f67a2004a68154485ae00cbede799, 2026-12-28T22:12:18Z-2026-12-29T00:49:51Z) completed with conclusion=success across all 24 executed jobs (0 failed steps; 3 expected release-qualification skips):
- identity (162074202895): success
- build (162074830025): success (candidate-e091040a8c53f622b461824172bfac73, gen 1, sase==0.20.0, sase-core-rs==0.47.4, core pin 11490581e77942a39aadd3d8d6a427591a9eb545)
- stash (162075228773): success
- exercise-legs: ubuntu-latest wheel (162075228614), ubuntu-latest sdist (162075228785), macos-latest wheel (162075228731), macos-latest sdist (162075228690): all success
- exercise (162079300519): success (4/4 legs green)
- qualify-prepare (162075228697): success
- qualify-ci / prepare (162075571112), build-core / build-core (162075883941), ace-page-group-isolation (162080943129), lint (162080943181), perf-floors (162080943220), visual-test (162080943235, advisory), tutorial-tests (162080943321), test (3.12) (162080944983), test (3.13) (162080945135), test (3.14) (162080945001): all success
- qualify-ci / docs-build (162075573302), release-core-floor-smoke (162075574405), test-shard (162080946743): skipped (expected)
- qualify (162149578959): success
- publish (162149874111): success
- confirm-install: ubuntu-latest (162150324505) and macos-latest (162150324449): both success (installed sase==0.20.0 + sase-core-rs==0.47.4 from PyPI)
- confirm (162153021687): success (un-drafted release v0.20.0 and uploaded confirmation receipt)

Live GitHub & PyPI verification (5-point proof):
1) PyPI https://pypi.org/pypi/sase/0.20.0/json (HTTP 200): 1 wheel (sase-0.20.0-py3-none-any.whl, 24503139 bytes, sha256:5098927f5238d14643694ea0af0c0a949b28f2919469783ced5d9691baf16f99) and 1 sdist (sase-0.20.0.tar.gz, 20171740 bytes, sha256:b669ed122e95f26991f131edcc9e3d372425af531385c8b2269f781965ddb5e8), neither yanked.
2) Both SHA-256 digests and sizes match candidate-manifest.json on GitHub release v0.20.0 (id 501536611, https://github.com/sase-org/sase/releases/tag/v0.20.0, draft=false, published_at=2026-12-29T00:49:44Z, 8 assets); refs/tags/v0.20.0 == 777a4833fd7f67a2004a68154485ae00cbede799.
3) PyPI provenance attestations for both files name GitHub publisher sase-org/sase, workflow release.yml, environment pypi.
4) Release run 52396583858 green through confirm including Ubuntu and macOS installs.
5) Outside any checkout (cd /tmp), 'uv tool run --refresh --from sase==0.20.0 sase version -j' reports sase 0.20.0 and sase-core-rs 0.47.4 (wheel, git=null, warnings=[]).
Attached complete 5-point proof to sase-264 as sase-0.20.0-pypi-proof.md (public, 15.03 KiB, sha256:7d3b058380b0, note #3 on sase-264) and kept workspace clean.

Pre-steward-restart verification:
- release-steward.yml (390169867) remains disabled_manually; repo Actions variables are empty (RELEASE_STEWARD_MERGE_ENABLED unset); PR 327 remains open and unmerged.
- '.venv/bin/python tools/release_watch --once --json' exited 0, read v0.20.0 cleanly as confirmed (confirmed=true, confirmation_complete=true, py_files_present=2/2, manifest_mismatch=false, evidence_mismatch=false, py_digest_conflict=false, py_extra_files=false), and proposed NO train_action and NO escalation (primary.kind=core_cut_red for unrelated sase-core run 52354798903 on master's newer core pin, explicitly refusing retry).

Staged second human gate custom-4fe32b93-db2d-473e-8019-c14d8dce0626 (staged_id=36489f7d-fab9-4375-87e8-bb330ecbae98, query='(enable_steward AND add_tag_ruleset) OR leave_off', both AND options default-selected, auto=false) to enable release-steward.yml and add active v* tag protection ruleset release-tag-integrity (blocking update, deletion, non_fast_forward while keeping tag creation allowed). Leaving sase-264.1.3 open until this gate settles.

[2026-12-29T01:14:18Z · sase-264.1.3--3] Steward-restart & tag-ruleset gate custom-4fe32b93-db2d-473e-8019-c14d8dce0626 settled via TUI at 2026-12-29T01:10:48Z (caller=human, feedback=none). Selected options: enable_steward, add_tag_ruleset (2 of 2 commands completed).

Verified live GitHub and workspace state:
- release-steward.yml (workflow id 390169867, .github/workflows/release-steward.yml): state=active (updated_at=2026-12-28T20:10:46-05:00).
- Repository tag ruleset release-tag-integrity (id 30753730, https://github.com/sase-org/sase/rules/30753730): target=tag, enforcement=active, include=["refs/tags/v*"], exclude=[], rules=[update, deletion, non_fast_forward] (tag creation remains allowed), bypass_actors=[], current_user_can_bypass=never.
- Repository Actions variables: total_count=0 (RELEASE_STEWARD_MERGE_ENABLED remains unset).
- Tag refs/tags/v0.20.0: still 777a4833fd7f67a2004a68154485ae00cbede799 (unmoved); GitHub release v0.20.0 (id 501536611, https://github.com/sase-org/sase/releases/tag/v0.20.0) published (draft=false, 8 assets).
- PR 327 (https://github.com/sase-org/sase/pull/327): still open and unmerged (state=open, merged=false).
- Proof attachment on sase-264: verified sase-0.20.0-pypi-proof.md (15.03 KiB, sha256:7d3b058380b0, note #3) attached on sase-264.
- Workspace & symbols: git status -s clean; sase bead epic-symbols sase-264.1.3 reported no entries.

[2026-12-29T01:14:26Z · sase-264.1.3--3] Phase publish verified and complete for sase 0.20.0. Approved publish gate custom-d2d03894-2152-4f46-a6b7-979238e7c6ed tagged v0.20.0 at fr

… and 1065 more characters

## Dependencies

- **Depends on:** [sase-264.1.2](sase-264.1.2.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-264.1.4](sase-264.1.4.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-264.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-264.1.3.md) | [sase-264.1.3](sase-264.1.3.md) | 0 |
