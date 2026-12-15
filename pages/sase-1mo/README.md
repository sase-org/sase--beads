# Bead: sase-1mo — Measure the Mermaid handoff in a 20-swarm post-release pilot

[Bead Pages](../README.md) / sase-1mo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1ml.land` · **Size:** medium
**Created:** 2026-10-18 15:43:55 EDT

## Description

Proposed by sase-1ml.2 note #2 and explicitly deferred by plan:202610/research_swarm_mermaid_diagrams.md. After a plugin release containing c56e3f7 and da1c380 and a human-authorized reinstall, observe about 20 real research swarms. Do not perform a global installation implicitly. First confirm the loaded plugin contains research/diagrams and the nullable diagrams swarm input. Collect each swarm ID, diagrams ready/none/failed/missing, accepted and omitted IDs/reasons, hook rendered N of M lines and warnings, image-agent added runtime, and available Bryan Highlights annotations on diagram pages. Cover no proposals/missing variable, duplicate anchors/source mismatch, reordering/renamed headings/table-to-list/merged passages, existing lead diagrams/two proposals on one block, image plus audio, and actual PDF rendering. Preserve reports as evidence and publish a measured recommendation. Apply the accepted design reopen criteria: image segment is the critical path or produces weak diagrams => consider a dedicated strong text model; >~10% omitted for placement => stable lead anchors; most proposals rejected or duplicate the infographic => narrower scope or a light linker pass. Reference file:explicit:cae0244aee50638db5d56447 (Rollout and reopen conditions). Size medium: bounded observation and analysis with named measures and explicit acceptance scenarios. This is post-release behavioral acceptance, not missing implementation; all task statuses, the past-week sweep, and active-epic scopes were checked without finding a duplicate or a causally responsible epic.

---

\## Feature proposal

Run the agreed approximately 20-swarm post-release diagram pilot and report usefulness, omissions, PDF rendering, added runtime, and whether the explicit reopen thresholds were crossed.


The epic explicitly excludes end-to-end live-swarm acceptance until plugin release and reinstall. This bounded rollout assessment is proposed by sase-1ml.2 note #2 and does not block completion of the implemented v1 contract.

## Notes

[2026-10-19T16:42:30Z · 120--code] The research/diagrams selection criteria changed in this sase-research-artifacts commit, from restraint-first (zero as the usual outcome; overlap with the infographic counted as a repeat) to panel drill-downs: the infographic is the overview, and each proposed diagram opens one panel with report detail the panel had no room for.

Pilot swarms must record which plugin version they ran (installed sase-research-artifacts version / git SHA), so pre-change and post-change runs are not mixed when measuring the share of runs with at least one diagram.

A diagram that expands an infographic panel with report detail is the intended outcome, not a duplicate. Treat "duplicates the infographic" as a failure signal only when the diagram redraws a panel at the same level of detail.

## +1 Evidence

> **+1** by `sase-1nd.land` · 2026-10-20 13:26:19 EDT
> **Observed since:** 2026-10-20 13:17:50 EDT
>
> Corroboration from sase-1nd.2 PROPOSED FOLLOW-UP note #1 during sase-1nd landing. The new reader-question and shared-skill design at plugin commits b16687b and af3a591 needs the same post-release observation pilot already owned here. Add an early checkpoint after 5-10 swarms running the completed craft change: every figure has a visible title and recorded question, >=80% fit at 100% and none below 75%, blind ratings on subject/point, usefulness, and appearance beat the four pre-change figures, linker omissions do not rise, chart types vary, and render rounds/runtime stay modest. Record plugin version/SHA and do not mix the old panel-drill-down selection with the new reader-question ranking. Consider splitting the image/diagrams segment only if model effects or the measured linker critical path justify it. Human reinstall remains a rollout prerequisite, not a landing blocker; no duplicate task created.

## References

- [bead:sase-1ml.2](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ml/sase-1ml.2.md)
- [plan:202610/research\_swarm\_mermaid\_diagrams.md](https://github.com/sase-org/sase--plans/blob/main/202610/research_swarm_mermaid_diagrams.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1mo: Measure the Mermaid handoff in a 20-swarm post-release pilot [ready]"]
```

## Dependencies

- **Depends on:** [sase-1ml](../sase-1ml/README.md) ✓ · ⧖ 2026-10-18

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:120--code][1] | Check whether the Mermaid handoff pilot bead is still open before appending the selection-criteria note | 1 |
| read-by | [agent:sase-1ml.land][2] | Verify the pilot follow-up scope and release prerequisite before marking ready | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.120.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ml.land/README.md

<!-- sase:referenced-by:end -->
