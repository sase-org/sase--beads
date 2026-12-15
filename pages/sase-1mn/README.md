# Bead: sase-1mn — Add a vault-free Bob Mermaid checker and migrate research diagram validation

[Bead Pages](../README.md) / sase-1mn

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1ml.land` · **Size:** large
**Created:** 2026-10-18 15:43:25 EDT · **Closed:** 2026-11-17 11:04:54 EST

## Description

Proposed by sase-1ml.2 note #1; approved epic plan plan:202610/research_swarm_mermaid_diagrams.md explicitly leaves this outside epic sase-1ml. The shipped research/diagrams macro at plugin commit da1c380 uses bob ref create <scratch>/check.md -o <scratch>/check_render.pdf -n -P <parent>; -P requires a Bob vault area/project despite a scratch-only validation. On 2026-10-18, bob ref diagrams --help exits 2: unrecognized subcommand diagrams. The accepted research design (file:explicit:cae0244aee50638db5d56447, Rollout and reopen conditions) also documents tall figures and a blank page under a heading without warnings. Open bob-cli through /sase_repo and plan a vault-free bob ref diagrams check <file.md> --json using its existing collector/renderer. Report per-diagram ok, error, width_pt, height_pt, scale; flag fitted height above about half the text box; fail nonzero on rendering failure; fit figures to text height minus a heading allowance. Once supported in a usable Bob release, migrate research/diagrams in sase-research-artifacts to it and remove the -P dependency, preserving fail-open behavior and verbatim validated sources. Size large because this requires planning the Bob CLI/render contract plus cross-project rollout. Duplicate searches across all task statuses, the past-week sweep, and active-epic scope review found no matching task or causally responsible active epic.

---

\## Feature proposal

Add a vault-free Bob Mermaid validation CLI with structured per-diagram render and size results, then migrate the research diagram producer to it.


Epic sase-1ml deliberately ships an already working scratch PDF validation command; the Bob CLI and page-fit changes are an optional follow-up in a separate project, not a defect caused by the epic. Proposed by sase-1ml.2 note #1.

## Notes

[2026-11-17T16:04:54Z · 1dg] Backlog triage: made moot by sase-research-artifacts cf00e1e (2026-10-19) "fix(research-diagrams): replace bob checks with Mermaid CLI" — research diagrams now render-check with mmdc and tests/test_no_bob_dependency.py forbids a bob dependency, so the planned migration is ruled out. Refile tall-figure fit warnings against bob-cli if still wanted.

## +1 Evidence

> **+1** by `sase-1nd.land` · 2026-10-20 13:26:37 EDT
> **Observed since:** 2026-10-20 13:17:50 EDT
>
> Corroboration from sase-1nd.2 PROPOSED FOLLOW-UP note #3 during sase-1nd landing: a vault-free renderer-parity check is the same desired capability already tracked here. Current plugin af3a591 now uses mmdc with a PDF-mirroring config and measured fit, so the old -P/vault-dependent command in this task description is historical, not a live producer dependency. The remaining benefit is testing the actual renderer configuration and page-fit behavior without a vault, rather than maintaining a manually mirrored config. Keep ownership in the renderer project; any later producer migration requires a usable published renderer contract and the existing fail-open behavior. The separately suggested house theme is not required for this parity checker and is declined for now without post-rollout evidence. No duplicate task created.

## References

- [bead:sase-1ml.2](https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ml/sase-1ml.2.md)
- [plan:202610/research\_swarm\_mermaid\_diagrams.md](https://github.com/sase-org/sase--plans/blob/main/202610/research_swarm_mermaid_diagrams.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1mn: Add a vault-free Bob Mermaid checker and migrate research diagram validation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ml.land][1] | Confirm persisted follow-up triage from the interrupted land turn | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ml.land/README.md

<!-- sase:referenced-by:end -->
