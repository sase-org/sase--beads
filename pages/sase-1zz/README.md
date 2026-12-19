# Bead: sase-1zz — Fix release train, steward, and CI blockers and publish the next sase release to PyPI

[Bead Pages](../README.md) / sase-1zz

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o2.md) · **Assignee:** `sase-1zz.land`
**Created:** 2026-12-17 16:41:34 EST
**Plan:** [202612/publish\_next\_sase\_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/publish_next_sase_release.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md

<!-- sase:links:end -->

## Description

Every blocking Master Gate and Full CI / qualification failure is fixed, the five release-train and steward defects across sase and sase-core are repaired, the burned v0.19.0 draft is abandoned by the live steward, sase-core publishes a complete release covering sase's pinned revision, release PR #327 (0.19.1) passes a full release.yml rehearsal and merges, the live steward train publishes and confirms the release on PyPI, and the published artifacts are independently verified and archived.

## Notes

[2026-12-19T01:51:03Z · sase-1zz.land] Land verification (Steps 1-3, proposing child epic sase_plan_finish_sase_0_19_1_release.md):
- Verified phases 1-4 closed done (sase-1zz.1: sase-core fbd166f6; sase-1zz.2: sase d611a69e; sase-1zz.3: sase a5e4b812; sase-1zz.4: sase 1b0e21d8c8, 473691b10a, 27fb4546e3, 5854e7dcd1, published sase-core-rs 0.46.9, abandoned burned v0.19.0, green install-smoke, green rehearse 50231485257). Zero sase-1zz --epic-symbol entries; zero child NO COMMIT notes; both epic DECISIONS (core_cut=dispatch, merge_approval=gate) honored.
- Uncovered remaining epic work blocking closeout: (1) sase-1zz.3 omitted three spec items: the publish job has_uploads guard on pypa/gh-action-pypi-publish@release/v1 for empty resume uploads, explicit 1-whl/1-tar.gz verification in stash, and a Python E2E steward abandon_candidate test; (2) sase-1zz.5 closed canceled after master/core moved during the merge-gate wait (sase-core PR #358 v0.46.10 is open & green after cut 50314169496 hit sase-1vv -> core_cut_red/CORE_LAG; active epic sase-209 makes Master Gate red on relaunch_hold.py toobig + deferred-kill tests), leaving sase 0.19.1 unpublished on PyPI (0.18.1 latest) and PR #327 open.
- Audited all commits since sase-1zz started across sase (43) and sase-core (12): no conflicts with or regressions of sase-1zz fixes.
- Follow-up triage via /sase_new_task:
  * sase-1zz.4 #1 (sase run / sase agent wait -a startup race): created ready large bug task sase-20j (related: sase-1wo).
  * sase-1zz.4 #2 (29 drifted visual PNGs): +1 sase-1ye (20 Agents-tab/question-panel PNGs), +1 sase-1f9 (intermittent history_past-frame_dark_60x30), and created ready large ci task sase-20k (related: sase-1ye) for the 8 deterministic models_panel_*/prompt_model_* PNG mismatches reproduced on clean origin/master 85f9a31599.
  * sase-1zz.4 #3 + sase-1zz.5 #5 (test_matrix_closed_epic_via_links_panel flake): +1 sase-1zf.
  * sase-1zz.5 #8 (core_cut_red / restore core release and refresh #327): +1 sase-1vv for the underlying sase-core timing flake; declined a separate task for cutting core/refreshing #327/publishing 0.19.1 because it is remaining sase-1zz epic work owned by the proposed child epic.
  * sase-1zz.5 #9 (src/sase/bead/relaunch_hold.py 1192 lines toobig violation): recorded DISCOVERED ISSUE on causally owning active epic sase-209; no standalone task filed.
- Proposing validated child epic sase_plan_finish_sase_0_19_1_release.md (parent_bead: sase-1zz) to finish the omitted release.yml/test items, cut sase-core, refresh/rehearse PR #327, gate-merge, publish/verify sase 0.19.1 on PyPI, and resume sase-1zz closeout.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1zz.1](sase-1zz.1.md) | Abandon unrecoverable sealed candidates in sase-core's release steward policy | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [sase-1zz.2](sase-1zz.2.md) | Fix deterministic Master Gate and recurring Full CI / qualification failures | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [sase-1zz.3](sase-1zz.3.md) | Repair release.yml, steward draft/merge-commit handling, and bump sase-core pin | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [sase-1zz.4](sase-1zz.4.md) | Publish sase-core, abandon burned v0.19.0, refresh PR | ✓ closed | medium | 2026-12-17 | 1 | 4 |
| [sase-1zz.5](sase-1zz.5.md) | Merge release PR, publish through the steward train, and verify sase on PyPI | ✓ closed | medium | 2026-12-17 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1zz: Fix release train, steward, and CI blockers and publish the next sase release to PyPI [in_progress]"]
    n1["sase-1zz.1: Abandon unrecoverable sealed candidates in sase-core's release steward policy [closed]"]
    n2["sase-1zz.2: Fix deterministic Master Gate and recurring Full CI / qualification failures [closed]"]
    n3["sase-1zz.3: Repair release.yml, steward draft/merge-commit handling, and bump sase-core pin [closed]"]
    n4["sase-1zz.4: Publish sase-core, abandon burned v0.19.0, refresh PR [closed]"]
    n5["sase-1zz.5: Merge release PR, publish through the steward train, and verify sase on PyPI [closed]"]
    n6["sase-1zz.6: Finish release.yml gaps, cut sase-core, and publish sase 0.19.1 to PyPI [in_progress]"]
    n7["sase-1zz.6.1: Finish remaining sase-1zz.3 release.yml guards and steward E2E test [closed]"]
    n8["sase-1zz.6.2: Cut sase-core release, verify Master Gate, refresh PR [closed]"]
    n9["sase-1zz.6.3: Merge release PR [closed]"]
    n10["sase-1zz.6.4: Clear Master Gate, qualify PR 327 and verify the public sase 0.19.1 release [in_progress]"]
    n11["sase-1zz.6.4.1: Repair the two reproducible Master Gate failures [closed]"]
    n12["sase-1zz.6.4.2: Verify the landed fixes and rehearse the current release PR [in_progress]"]
    n13["sase-1zz.6.4.3: Obtain merge approval and prove publication from public PyPI [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n6 --> n7
    n6 --> n8
    n6 --> n9
    n6 --> n10
    n10 --> n11
    n10 --> n12
    n10 --> n13
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
    n4 -.-> n5
    n7 -.-> n8
    n8 -.-> n9
    n11 -.-> n12
    n12 -.-> n13
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zz.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.1/README.md) | [sase-1zz.1](sase-1zz.1.md) | 1 |
| [bbugyi200.athena.sase-1zz.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.2/README.md) | [sase-1zz.2](sase-1zz.2.md) | 1 |
| [bbugyi200.athena.sase-1zz.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.3/README.md) | [sase-1zz.3](sase-1zz.3.md) | 1 |
| [bbugyi200.athena.sase-1zz.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.4.md) | [sase-1zz.4](sase-1zz.4.md) | 4 |
| [bbugyi200.athena.sase-1zz.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.5/README.md) | [sase-1zz.5](sase-1zz.5.md) | 0 |
| [bbugyi200.athena.sase-1zz.6.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.6.1.md) | [sase-1zz.6.1](sase-1zz.6.1.md) | 1 |
| [bbugyi200.athena.sase-1zz.6.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.6.2.md) | [sase-1zz.6.2](sase-1zz.6.2.md) | 0 |
| [bbugyi200.athena.sase-1zz.6.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.6.3/README.md) | [sase-1zz.6.3](sase-1zz.6.3.md) | 0 |
| [bbugyi200.athena.sase-1zz.6.4.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.6.4.1/README.md) | [sase-1zz.6.4.1](sase-1zz.6.4.1.md) | 1 |
| [bbugyi200.athena.sase-1zz.6.4.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.6.4.2/README.md) | [sase-1zz.6.4.2](sase-1zz.6.4.2.md) | 0 |
| [bbugyi200.athena.sase-1zz.6.4.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.6.4.3/README.md) | [sase-1zz.6.4.3](sase-1zz.6.4.3.md) | 0 |
| [bbugyi200.athena.sase-1zz.6.4.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.6.4.land/README.md) | [sase-1zz.6.4](sase-1zz.6.4.md) | 0 |
| [bbugyi200.athena.sase-1zz.6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.6.land.md) | [sase-1zz.6](sase-1zz.6.md) | 0 |
| [bbugyi200.athena.sase-1zz.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.land.md) | [sase-1zz](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@fbd166f`](https://github.com/sase-org/sase-core/commit/fbd166f6f026cc2d5e2ccbe6294ec00949457ec6) | fix(release-steward): abandon unrecoverable sealed candidates instead of wedging in Waiting | [sase-1zz.1](sase-1zz.1.md) | 2026-12-17 17:12:41 EST |
| sase | [`a5e4b81`](https://github.com/sase-org/sase/commit/a5e4b812ca32dfc1d65b22c5d850603850d22fd2) | fix(release): repair release workflow and steward train facts | [sase-1zz.3](sase-1zz.3.md) | 2026-12-17 18:22:57 EST |
| sase | [`d611a69`](https://github.com/sase-org/sase/commit/d611a69e163ab68b5d9cd416e215740e325870f9) | fix(ci): resolve master-gate, GC, timing, native swap, and visual CI failures | [sase-1zz.2](sase-1zz.2.md) | 2026-12-17 18:45:42 EST |
| sase | [`1b0e21d`](https://github.com/sase-org/sase/commit/1b0e21d8c842dde9b377d33490559a32451fcc69) | fix(tests): mock launch\_selection target availability in agy effort tests | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 19:36:07 EST |
| sase | [`473691b`](https://github.com/sase-org/sase/commit/473691b10aba4234f62a323d787efb8f86cfcb00) | fix(release): accept refs/tags/ prefix in sealed manifest abandonment check | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 20:02:51 EST |
| sase | [`27fb454`](https://github.com/sase-org/sase/commit/27fb4546e337836fad4257441ae5f3c32baf915f) | fix(release): skip release-run attempt check for abandoned and veto observations | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 21:14:27 EST |
| sase | [`5854e7d`](https://github.com/sase-org/sase/commit/5854e7dcd15db87c1a32792be1e80658375fcefc) | fix(release): wait for prompt artifacts before agent wait and list in exercise\_release | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 23:52:37 EST |
| sase | [`6342ceb`](https://github.com/sase-org/sase/commit/6342cebaf40807c56227c7f10a3ce14a9f141208) | fix(release): skip empty PyPI publish and require a complete stash dist | [sase-1zz.6.1](sase-1zz.6.1.md) | 2026-12-18 22:10:14 EST |
| sase | [`33088cb`](https://github.com/sase-org/sase/commit/33088cb5ba6871b3f98389f0d5ba46778badb3e4) | fix(tests,tui): register snippet.apply\_retry and split oversized tests | [sase-1zz.6.4.1](sase-1zz.6.4.1.md) | 2026-12-19 00:53:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.land--code][1] | Check whether the active SASE epic caused or owns the two current toobig violations. | 2 |
| read-by | [agent:sase-1zz.1][2] | Need epic scope | 1 |
| read-by | [agent:sase-1zz.2][3] | Check parent epic sase-1zz and sibling phase status | 1 |
| read-by | [agent:sase-1zz.4--3][4] | Check epic state and sibling phases | 1 |
| read-by | [agent:sase-1zz.4--6][4] | Check parent epic sase-1zz status and notes before deciding how to handle the exercise-legs failure in sase-1zz.4 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.4.md

<!-- sase:referenced-by:end -->
