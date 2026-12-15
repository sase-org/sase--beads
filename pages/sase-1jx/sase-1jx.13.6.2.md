# Bead: sase-1jx.13.6.2 — Make wizard creates runnable for every provider

[Bead Pages](../README.md) / [sase-1jx.13.6](sase-1jx.13.6.md) / sase-1jx.13.6.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jx.13.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jx.13.land.md) · **Assignee:** `sase-1jx.13.6.2` · **Size:** medium
**Created:** 2026-10-12 19:35:35 EDT · **Closed:** 2026-10-12 20:32:00 EDT
**Plan:** [202610/new\_project\_wizard\_final\_repairs.md](https://github.com/sase-org/sase--plans/blob/main/202610/new_project_wizard_final_repairs.md)

## Description

create-path: give the TUI create submission a parse_create_ref-valid ref, hide visibility for forms without it, remove dead checkout_dir paths, keep custom bare_dir creates resumable, fix the agent refusal wording, and make the project help tests pass on Python 3.12.

## Notes

[2026-10-13T00:31:36Z · sase-1jx.13.6.2] PROPOSED FOLLOW-UP: Triage known/flaky just check failures — ToolRun 273cb3e17344009dabc48497edf90d4c ended no_new_failures (9 KNOWN, all touched=false with prior witnesses; 1 FLAKY), 55,381 passed and 10 failed; triage reported no existing task-bead owners.

[2026-10-13T00:32:00Z · sase-1jx.13.6.2] Verified: 162 focused tests passed; targeted create screenshots passed twice including TZ=UTC; just check triaged no_new_failures (55,381 passed, 9 KNOWN, 1 FLAKY; follow-up noted); epic-symbol audit empty.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1jx.13.6.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jx.13.6.2/README.md) | [sase-1jx.13.6.2](sase-1jx.13.6.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9d4e90e`](https://github.com/sase-org/sase/commit/9d4e90e51db406cd29e316089da6dac0103bb147) | fix(onboarding): repair create wizard provider flows | [sase-1jx.13.6.2](sase-1jx.13.6.2.md) | 2026-10-12 21:15:53 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jx.13.6.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1n6.1][2] | Check whether existing beads already track the reproducible clean-tree check failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jx.13.6.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1n6.1/README.md

<!-- sase:referenced-by:end -->
