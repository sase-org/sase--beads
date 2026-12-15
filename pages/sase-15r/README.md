# Bead: sase-15r — Research-swarm lineage derivation still keys on retired \_\_a/\_\_b draft suffixes

[Bead Pages](../README.md) / sase-15r

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ot](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ot.md) · **Size:** small
**Created:** 2026-09-21 16:19:52 EDT

## Description

`derive_research_swarm_lineage` in `src/sase/artifact_links/derive/_research_lineage.py` hard-codes the research-swarm draft suffixes as `_SWARM_SUFFIXES = ("__a", "__b")`. The `#research_swarm` xprompt in the `sase-research-artifacts` plugin renamed its researcher reports to per-provider suffixes (`<name>__cdx.md`, `__cld.md`, `__grk.md`, `__mus.md`, `__gem.md`) under `<YYYYMM>/<name>/`, so a lead report `<name>/<name>.md` now never emits `derives-from` rows to its drafts: the derivation only looks for `<name>__a.md` / `<name>__b.md` siblings, which current swarms never write. `tests/artifact_links/test_research_lineage.py` still fixtures only `widget__a.md` / `widget__b.md`, so the suite stays green.

The same stale naming appears in `src/sase/sdd/templates/sidecar-research-README.md` ("research-swarm drafts such as `<topic>__a.md`, `<topic>__b.md`").

Suggested direction: derive from any `<stem>__<suffix>.md` sibling in the lead's directory (or from a declared suffix set) rather than a hard-coded pair, and consider how a planned `<stem>__critique.md` companion (an optional `#research_swarm` critique agent) should relate — it is a review of the lead, not a consolidation source, so it should not become a `derives-from` target.

Found while planning the `#research_swarm` critique option; not caused by that work.

---

\## Bug

- **Location:** `src/sase/artifact_links/derive/_research_lineage.py:_SWARM_SUFFIXES`

Create <month>/widget/widget.md plus widget__cdx.md and widget__cld.md (the suffixes #research_swarm writes today) and call derive_research_swarm_lineage on research:<month>/widget/widget.md: it returns () instead of two derives-from candidates. The same call with widget__a.md/widget__b.md returns two.

Every current research-swarm lead report is missing its derives-from lineage links to the researcher drafts it consolidated, so artifact-link views cannot trace a consolidated report back to its sources.

## +1 Evidence

> **+1** by `research.2z.final` · 2026-09-30 10:39:02 EDT
> **Observed since:** 2026-09-30 10:25:59 EDT
>
> Independent confirmation on master @8a00076f1f during #research_swarm linker-agent research (4 of 5 swarm researchers flagged it too): _SWARM_SUFFIXES is still ("__a", "__b"). New angle: the planned opt-in linker makes the lead write <name>/<name>__final.md and a linker publish <name>/<name>.md, so the fix should treat __final.md as the published report's derives-from source (and drafts as __final's sources), not as a sibling draft. The #research xprompt's registration example label (research:202609/topic__a.md) also still cites __a. See research:202609/research_swarm_linker_agent/research_swarm_linker_agent.md.

> **+1** by `research.7s.cld` · 2026-12-05 07:39:49 EST
> **Observed since:** 2026-12-05 07:24:48 EST
>
> Still present on master @25d7ede23f: _SWARM_SUFFIXES = ("__a", "__b"). Additional details: with a linker the lead now writes <name>/<name>__final.md, so the sibling lookup <stem>__a.md from a 'x__final' stem can never match <name>__cdx.md etc.; docs/reference/artifact-links.md ('A research lead derives-from its on-disk __a and __b research-swarm siblings') repeats the stale claim. Found while researching plan=true for #research_swarm (report research:202612/research_swarm_plan_agent__cld.md).
>
> **References:** file:explicit:267f02ab90f6b7d52614749f

## References

- file:explicit:267f02ab90f6b7d52614749f

## Lineage

```mermaid
flowchart TD
    n0["sase-15r: Research-swarm lineage derivation still keys on retired __a/__b draft suffixes [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2z.final][1] | Need the candidate report for stale research lineage deriver duplicate check | 1 |
| read-by | [agent:research.30.gem][2] | Check task bead sase-15r details | 1 |
| read-by | [agent:research.37.cld][3] | Check status of research-swarm lineage deriver bead for research_swarm improvement report | 1 |
| read-by | [agent:research.37.final][4] | Confirm status of research lineage deriver bug cited by three swarm reports | 1 |
| read-by | [agent:research.37.gem][5] | Understand research swarm lineage bug | 1 |
| read-by | [agent:research.6j.cld][6] | Evaluating bug task beads for ranked fix list | 2 |
| read-by | [agent:research.7s.cld][7] | Need the candidate report to check semantic duplicate of stale lineage suffix finding | 1 |
| read-by | [agent:research.7s.final][8] | Check whether the stale __a/__b lineage derivation bug is already tracked before corroborating | 1 |
| read-by | [agent:research.8p.cld][9] | Audit link derivation and v2 epic status for blog disclaimer | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2z.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.gem/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.37.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.37.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.37.gem/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.7s.cld/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.7s.final/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.8p.cld/README.md

<!-- sase:referenced-by:end -->
