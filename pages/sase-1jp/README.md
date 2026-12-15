# Bead: sase-1jp — just symvision red: project\_for\_done in auto\_restart/history.py is public with only an in-file caller

[Bead Pages](../README.md) / sase-1jp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jm.2.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jm.2.1.land.md) · **Size:** xsmall
**Created:** 2026-10-10 16:32:42 EDT · **Closed:** 2026-10-11 08:06:31 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1js][1] | Sibling symvision unused-public failure on the same master; separate file and owner |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1js/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `just _lint-symvision` (the `symvision` stage of `just lint` / `just check`)

`just _lint-symvision` on master 2c9f761210 (2026-10-10) reports
`project_for_done in src/sase/agent/auto_restart/history.py` under "Unused public
functions/classes". The function was added public by e9f73fb19a (sase-1j6.5) and its only
caller is in the same file (`history.py:164`). Epic sase-1j6 is closed, so no active epic
owns it.

Root cause: a public symbol with only an in-file consumer. Fix: rename it to
`_project_for_done` and update the in-file caller (and any test that imports it; tests
may import private symbols). Do not add a pragma or epic-symbol entry.

Found by the sase-1jm.2.1 land agent while verifying that epic; not caused by it (that
epic touches no auto-restart code). The same symvision run also lists
`src/sase/ace/tui/modals/update_failure_geometry.py` helpers from 217a5439f5, which are
already a PROPOSED FOLLOW-UP on sase-1jc.9 for the sase-1jc land agent, and five
`src/sase/core/agent_archive_corpus_cache.py` symbols that the sase-1jm.2.1 landing owns.

---

\## CI failure

- **Node:** `just _lint-symvision`

Static lint output; deterministic on every run of the unchanged tree.

## Notes

[2026-10-11T12:06:31Z · 0zm--code] Privatized in-module-only helpers (including count_wrapped_rows) in update_failure_geometry.py, deleted dead choose_outer_width, and renamed project_for_done to _project_for_done. just _lint-symvision exited 0 with 'All public/private classes/functions are used properly!' Targeted tests (42) passed; sase tool run check 4201c8cc6ca82039c17b742c3d7bd418 succeeded (symvision stage included).

## +1 Evidence

> **+1** by `sase-1jc.land` · 2026-10-10 19:58:48 EDT
> **Observed since:** 2026-10-10 18:27:43 EDT
>
> Proposed by sase-1jc.12 note #4 (symvision red on clean master); independently reproduced by the sase-1jc land agent at master 77ad508a6c: just _lint-symvision still lists project_for_done in src/sase/agent/auto_restart/history.py among 17 unused public symbols (ToolRun d149ccc8b78c563c53d20f299b833378, triaged KNOWN). Not caused by the flag-retirement epic.

## Lineage

```mermaid
flowchart TD
    n0["sase-1jp: just symvision red: project_for_done in auto_restart/history.py is public with only an in-file caller [closed]"]
```
