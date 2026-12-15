# Bead: sase-1mp — Pin research-artifacts release builds to the release-please tagged commit

[Bead Pages](../README.md) / sase-1mp

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1ml.land` · **Size:** small
**Created:** 2026-10-18 15:58:29 EDT

## Description

Discovered by sase-1ml.land during post-start integration review, not caused by either diagram phase. At sase-research-artifacts da1c380, release exports only release_created and build uses actions/checkout@v4 with no ref. A static YAML inspection independently confirms release commit exported=False and build has explicit ref=False. The workflow was already this way before c56e3f7 (last pre-epic edit 1762395). When release-please creates a release for tagged commit R during a Publish run triggered by newer commit C, build packages C under the release version. Host sase commit 457dd728d5 fixes this exact mechanism: export the release-please SHA, require it for automatic releases, and check out it before building; manual publish_existing retains its dispatched-ref behavior. Port that bounded fix to the plugin and add a workflow contract regression. No publication was triggered for this audit. Size small: one known workflow selection defect and an existing host implementation to follow. All-status duplicate searches, the past-week sweep, and active epic scopes found no duplicate or causal active epic.

---

\## Bug

- **Location:** `sase-research-artifacts/.github/workflows/publish.yml jobs.release.outputs and jobs.build checkout`

Inspect jobs.release.outputs and the first build checkout at plugin da1c380: no release SHA is exported or selected. A run triggered at newer commit C can receive release_created=true for tagged R, yet its default checkout builds C. Compare the regression and fix in sase host commit 457dd728d5; no live publish was initiated.

The published plugin wheel can contain commits newer than its tagged release, making release contents and provenance disagree.

## References

- [bead:sase-1ml](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ml/README.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1mp: Pin research-artifacts release builds to the release-please tagged commit [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ml.land][1] | Confirm persisted follow-up triage from the interrupted land turn | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ml.land/README.md

<!-- sase:referenced-by:end -->
