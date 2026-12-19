# Bead: sase-20u — sase-bob seven research-mode unit tests fail with research\_swarm\_unavailable without sase-research-artifacts

[Bead Pages](../README.md) / sase-20u

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.10.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.land/README.md) · **Size:** small
**Created:** 2026-12-19 08:03:56 EST

## Description

Proposed by Epic 5 phase `sase-1yx.10.1.4` (note #1) during `sase-bob` `just check` on clean `origin/main` (`592807265cee`) and independently reproduced on `sase-bob@45d8a8aa97b6b7e0031bbb00356f7a5046f6ef5d` (`7 failed in 0.71s` when `sase.macro.loader.get_all_macros` returns `{}`).

\## Failing unit tests (7 tests in `sase-bob`)

- `tests/test_scan.py::test_qualify_exposure_and_recheck_destination_respect_mode_visibility`
- `tests/test_draft.py::test_research_mode_intake_draft_and_claim_default_and_linker`
- `tests/test_draft.py::test_research_reclaim_recognizes_restored_research_tag`
- `tests/test_harvest.py::test_research_harvest_grant_proof_and_declined_via_tick`
- `tests/test_preview_area_check.py::test_preview_shows_all_modes_without_task_text_or_project_keys`
- `tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from`
- `tests/test_reactions.py::test_research_drop_checks_lead_agent_live_status`

\## Root cause

When `capabilities` is not passed into `qualify_exposure` / `tick` / `preview`, `bob_sase.enforcement.detect_research_swarm_macro()` (`src/bob_sase/enforcement.py:121,191,474`) inspects ambient `sase.macro.loader.get_all_macros()` for `#research_swarm` (provided by the optional `sase-research-artifacts` plugin). Unlike sibling unit tests (`tests/test_scan.py:1053`, `tests/test_harvest.py:1241`, `tests/test_preview_area_check.py:169`), these 7 unit tests do not inject `ModeCapabilities(research_swarm_macro=True)` or patch `detect_research_swarm_macro`, so they deterministically refuse with `research_swarm_unavailable` in any venv that does not have `sase-research-artifacts` installed.

\## Suggested fix

Inject `ModeCapabilities(research_swarm_macro=True)` or patch `bob_sase.enforcement.detect_research_swarm_macro` in the unit test harness/fixtures used by those 7 tests so the unit suite is isolated from optional ambient plugins while keeping explicit negative-capability tests intact.

---

\## CI failure

- **Node:** `tests/test_scan.py::test_qualify_exposure_and_recheck_destination_respect_mode_visibility`

Reproduced 7/7 deterministic failures whenever sase.macro.loader.get_all_macros() lacks #research_swarm because these unit tests do not inject ModeCapabilities(research_swarm_macro=True) unlike sibling unit tests.

## +1 Evidence

> **+1** by `sase-20w.land` · 2026-12-19 12:35:07 EST
> **Observed since:** 2026-12-19 12:30:05 EST
>
> Corroborated from epic sase-20w phase sase-20w.3 (note #1, ToolRun 39b9ceae2e078b4c7d82270dc56fba33): 7 sase-bob research-mode unit tests failed as KNOWN on clean origin/main without sase-research-artifacts.

## Lineage

```mermaid
flowchart TD
    n0["sase-20u: sase-bob seven research-mode unit tests fail with research_swarm_unavailable without sase-research-artifacts [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.10.1.land][1] | Verify newly created CI task beads sase-20t and sase-20u are ready and linked properly | 1 |
| read-by | [agent:sase-20d.3][2] | Verify exact tracked CI failure reproducing on clean sase-bob base tree | 1 |
| read-by | [agent:sase-20v.1.4][3] | Confirm this bead already tracks the seven research_swarm_unavailable sase-bob unit failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20d.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.4/README.md

<!-- sase:referenced-by:end -->
