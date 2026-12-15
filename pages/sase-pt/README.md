# Bead: sase-pt — Publish the first sase-research-artifacts release from CI

[Bead Pages](../README.md) / sase-pt

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.064](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.064.md) · **Assignee:** `sase-pt.land`
**Created:** 2026-08-18 10:34:46 EDT · **Closed:** 2026-08-18 13:40:01 EDT
**Plan:** [202608/research\_artifacts\_first\_release.md](https://github.com/sase-org/sase--plans/blob/main/202608/research_artifacts_first_release.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/research_artifacts_first_release.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/research_artifacts_first_release.md

<!-- sase:links:end -->

## Description

sase-research-artifacts has a real GitHub release and a matching distribution on PyPI, published end to end by the repo's own Publish workflow, with the SASE_RELEASE_TOKEN and trusted-publishing prerequisites proven rather than assumed.

## Notes

[2026-08-18T17:40:01Z · sase-pt.land] Verified all 4 phases against source and commits in the linked repo sase-org/sase-research-artifacts (opened via sase repo open). Live state confirmed directly: git tag v0.2.0 = 253aa62 on origin/master; GitHub release https://github.com/sase-org/sase-research-artifacts/releases/tag/v0.2.0 published; PyPI https://pypi.org/project/sase-research-artifacts/0.2.0/ carries the wheel+sdist with sha256 matching the downloaded artifact (4bf695c9...); pyproject.toml and .release-please-manifest.json both read 0.2.0 on master; Publish run 32160158404 and CI 32160158435 both green. CHANGELOG.md still has the two known cosmetic issues (404 compare/v0.1.0...v0.2.0 link, stray trailing '## Changelog' heading) left deliberately under plan option A -- filed as task sase-py rather than fixed inline, since fixing changelog prose was out of this epic's stated goal. Integration: searched this repo's git log since the epic's start (2026-08-18 10:34:46) and found zero commits touching src/sase/artifact_providers/, .github/workflows/, or anything release/PyPI/research-related, so nothing here needed to adopt or was duplicated by this epic's work. Found one live integration point instead: phase sase-p3.15.3 (epic sase-p3.15, still IN_PROGRESS) has the same 'cut the first PyPI release' goal as part of its own broader scope (pin plugins.required + retire the git-repo install fallback); left a detailed INTEGRATION NOTE on that bead with the exact release facts (token root cause, PR #1, merge SHA 253aa62, wheel sha256) so its worker does not redo the Publish-workflow diagnosis and can proceed straight to pinning/retiring. Did not touch that phase's code -- it is that epic's own scope. Filed both PROPOSED FOLLOW-UP notes as task beads per the plan's verify-phase step 3: sase-py (CHANGELOG cosmetics) and sase-pz (sase>=0.17.0 install floor, plan-mandated). No --epic-symbol entries existed for sase-pt. No parent bead on this epic.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-pt.1](sase-pt.1.md) | Prove the prerequisites and rehearse the unexercised release path | ✓ closed | medium | 2026-08-18 | 1 | 0 |
| [sase-pt.2](sase-pt.2.md) | Exercise SASE\_RELEASE\_TOKEN and open the release PR | ✓ closed | small | 2026-08-18 | 0 | 0 |
| [sase-pt.3](sase-pt.3.md) | Merge the release PR and drive the publish pipeline green | ✓ closed | medium | 2026-08-18 | 0 | 0 |
| [sase-pt.4](sase-pt.4.md) | Verify the published artifact and record the install blocker | ✓ closed | small | 2026-08-18 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-pt: Publish the first sase-research-artifacts release from CI [closed]"]
    n1["sase-pt.1: Prove the prerequisites and rehearse the unexercised release path [closed]"]
    n2["sase-pt.2: Exercise SASE_RELEASE_TOKEN and open the release PR [closed]"]
    n3["sase-pt.3: Merge the release PR and drive the publish pipeline green [closed]"]
    n4["sase-pt.4: Verify the published artifact and record the install blocker [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-pt.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-pt.1.md) | [sase-pt.1](sase-pt.1.md) | 0 |
