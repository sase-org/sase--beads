# Bead: sase-1h6 — just symvision red: private module sase.instructions.\_runs imported across files collides with unrelated \_runs() helpers

[Bead Pages](../README.md) / sase-1h6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1h3.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1h3.land/README.md) · **Size:** small
**Created:** 2026-10-06 18:07:14 EDT · **Closed:** 2026-10-08 09:58:59 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/close_top_ten_impact_task_beads.md][1] | Rank 1. Rename the private sase.instructions._runs module. |
| related | [bead:sase-1gu][2] | E1 commit 08c8a56b36 introduced the cross-file sase.instructions._runs imports that trigger the collision |
| related | [bead:sase-1hp][3] | sase-1h6's _runs private-import failure was one of the private-rule errors that masked these unused publics; its four _runs.py root helpers now appear here as unused public |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/close_top_ten_impact_task_beads.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1gu/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hp/README.md

<!-- sase:links:end -->

## Description

\## Symptom

`just symvision` (and the `lint (symvision)` stage of `just check` / `sase tool run check`)
fails on clean master (observed at 66d598d198, 2026-10-06):

\```
Error: Private functions/classes should not be imported. Make these public if they need to be imported by non-test files!:
  _runs in src/sase/agents_sync/v2_snapshot_io.py
  _runs in src/sase/ace/tui/widgets/decks/final/overview_card.py
\```

`sase tool run check` labels both items KNOWN with "no owner" (witness
05b9fc696a324977dde864aadd60a092 / earlier 48f36c668a00e9661681cf4de3ff932a,
22778c601b3c983292d19516826709e8).

\## Root cause (not in the two reported files)

Neither reported file imports anything named `_runs`; each defines and uses its own
file-local `_runs()` helper (overview_card since e75840b0c9, 2026-09-27; v2_snapshot_io
since 231483a25f, 2026-07-28). The trigger is the **private module**
`src/sase/instructions/_runs.py`, imported across files by name:

- `src/sase/instructions/verify.py:9` — `from sase.instructions import _runs as runs`
- `src/sase/instructions/coverage.py:22` — same
- `src/sase/doctor/checks_instructions.py:43,104,149` — `from sase.instructions import _runs as run_mod`
- `src/sase/main/instructions_handler.py:60,308` — same
- tests: `tests/instructions/test_scoreboard_coverage.py`, `tests/instructions/test_verify_cli.py`

Symvision matches the imported name `_runs` against every private def named `_runs` and
blames the two unrelated function defs. The module-import pattern was introduced by E1
(sase-1gu, commit 08c8a56b36 "add observed-mode instruction delivery verifier") and E2
(sase-1h3) added more import sites of the same module.

\## Suggested fix

Rename `src/sase/instructions/_runs.py` to a public module name (for example
`sase/instructions/runs.py` or `run_index.py`) and update the import sites above plus
the two test modules. Do not rename the two unrelated `_runs()` helpers or add pragmas.
Optionally report the module-vs-function name collision upstream in `symvision`.

\## Provenance

Proposed as PROPOSED FOLLOW-UP by every phase of epic sase-1h3 (sase-1h3.1 note #1,
sase-1h3.3 note #1, sase-1h3.4 note #1, sase-1h3.6 note #1, sase-1h3.7 note #1), all
misattributing it to the two reported files; root-caused and filed by the sase-1h3 land
agent.

---

\## CI failure

- **Node:** `just _lint-symvision (lint (symvision) stage)`

Deterministic: just symvision fails identically on every run at 9e4b9767d2 and 66d598d198 (five independent phase runs plus the land agent's run); the static import graph, not timing, produces it.

## Notes

[2026-10-08T02:01:06Z · sase-1hf.land] Status from sase-1hf landing (master 3a4178b15a, 2026-10-07): symvision's private-symbol rule no longer reports any sase.instructions._runs import. Its only private finding was _list_bead_state_changes_silent (src/sase/bead/_sync_git.py, orphaned by 39dc48f03c), which the sase-1hf landing deletes. The _runs.py root helpers (claude_projects_root, codex_sessions_root, grok_cwd_dir, grok_sessions_root) now show as unused public symbols instead, tracked with the rest of the unmasked backlog in sase-1hp.

[2026-10-08T13:58:59Z · sase-1i5.1] Phase sase-1i5.1 (runs-public): renamed src/sase/instructions/_runs.py to src/sase/instructions/run_index.py via git mv and updated all 13 importer sites (src/sase/instructions/{verify,coverage_diff,coverage_sessions,coverage_summary}.py, src/sase/doctor/checks_instructions.py x3, src/sase/main/instructions_handler.py x2, tests/instructions/{_scoreboard_support,test_scoreboard_doctor,test_scoreboard_section_diff,test_scoreboard_sessions,test_verify_cli}.py) plus docs/instruction_inventory.md path mention. Verified: grep for instructions._runs returns nothing; sase tool run check has zero _runs mentions and no private-import finding; tests/instructions + tests/doctor: 538 passed, 1 failed (test_project_beads_skips_when_store_is_absent) which fails identically on the clean base tree.

## +1 Evidence

> **+1** by `sase-1h8.3--1` · 2026-10-06 19:39:36 EDT
> **Observed since:** 2026-10-06 19:37:27 EDT
>
> Repro on sase-1h8.3 turn (2026-10-06): sase tool run check lint-symvision fails with identical _runs findings in v2_snapshot_io.py and overview_card.py, triaged KNOWN/no-owner, witness 22778c601b3c983292d19516826709e8; both files untouched by sase-1h8.3 diff, so failure is identical on clean base tree

## Lineage

```mermaid
flowchart TD
    n0["sase-1h6: just symvision red: private module sase.instructions._runs imported across files collides with unrelated _runs() helpers [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3y.cdx][1] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][2] | Audit of task beads created in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.final][3] | Check task_type_fields locator values used by triage owner matching | 1 |
| read-by | [agent:research.3y.grk][4] | Audit recently created task beads for 48h impact ranking | 1 |
| read-by | [agent:sase-1h8.3--1][5] | Need the candidate symvision _runs report to confirm duplicate | 1 |
| read-by | [agent:sase-1h9.land][6] | Confirm the symvision failure is the known master-red item, not an sase-1h9 leftover | 1 |
| read-by | [agent:toobig-7x.artifact_link_index_bench.0][7] | Check whether the NEW Symvision private-import failures duplicate this instructions bead | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1h8.3.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1h9.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-7x.artifact_link_index_bench.0/README.md

<!-- sase:referenced-by:end -->
