# Bead: sase-1xv — Project alternation before a macro swarm sends all but the first swarm agent to home

[Bead Pages](../README.md) / sase-1xv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6l.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6l.cld/README.md) · **Size:** medium
**Created:** 2026-12-13 18:39:04 EST · **Closed:** 2026-12-14 10:04:07 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1y1][1] | Same symptom; sase-1xv fixed the case where each branch is only a project |
| related | [bead:sase-1y2][2] | Same function and symptom, different input |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1y1/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1y2/README.md

<!-- sase:links:end -->

## Description

When a prompt picks projects with an alternation and then uses a macro swarm, only the swarm's first agent gets a project. Every later agent gets no workspace ref, so the default `#git:home` is added and it runs in home. Nothing warns about it.

Cause: `leading_vcs_ref_text()` in `src/sase/agent/_macro_swarm_parsing.py` only recognizes a plain leading ref. For a leading `%{...}` it returns None, so `_expand_multiple_embedded_macro_swarm_references()` in `src/sase/agent/macro_swarm.py` gives the later segments nothing to inherit.

Likely fix: split on the project alternation first, then expand the swarm once per project. A prototype that did this produced one complete swarm per project, each with its own clan. Copying the alternation into every segment is not enough, because both projects would then share one clan.

Found while researching multiple project tags (`+bob +sase`). That feature would make this prompt shape much more common, so its plan should include or depend on this fix.

---

\## Bug

- **Location:** `src/sase/agent/_macro_swarm_parsing.py leading_vcs_ref_text`

Expand `%{+sase | +bob-cli} #research_swarm: foo` with `canonicalize_project_aliases_in_prompt`, then `expand_macro_swarms_with_metadata`, then `normalize_default_vcs_workflow_segment` on each segment. Segment 1 holds both project refs; segments 2 and 3 hold `#git:home`. With `+sase #research_swarm: foo`, all three segments hold the sase ref. Read-only planner probe against the installed sase on 2026-12-13; no agents were launched.


Most of a swarm runs in home instead of the chosen projects, with no error or warning.

## Notes

[2026-12-14T02:19:02Z · sase-1xx.3] Fixed by phase sase-1xx.3 (epic sase-1xx), pending its commit. A prompt that starts with a project alternation now expands the whole swarm once per project, each with its own clan. Do not start separate work; the epic land agent closes this bead.

[2026-12-14T15:04:07Z · sase-1xx.land] Fixed by epic sase-1xx phase 3 (cb14d73d62) and rechecked by its land agent on 370040eb26: '%{+bob-cli | +sase} #research_swarm: foo' and '+bob-cli +sase #research_swarm: foo' each plan 8 agents, one whole swarm per project with its own clan and none in home. A branch that also sets a model is still open as sase-1y1.

## References

- research:202612/multiple\_project\_tags\_\_cld.md

## Lineage

```mermaid
flowchart TD
    n0["sase-1xv: Project alternation before a macro swarm sends all but the first swarm agent to home [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xx.3][1] | Phase fixes this bug | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.3/README.md

<!-- sase:referenced-by:end -->
