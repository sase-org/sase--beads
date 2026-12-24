# Bead: sase-24e.1.1 — Show followable sections correctly in sase

[Bead Pages](../README.md) / [sase-24e.1](sase-24e.1.md) / sase-24e.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-24e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-24e.plan.md) · **Assignee:** `sase-24e.1.1` · **Size:** small
**Created:** 2026-12-23 21:52:30 EST · **Closed:** 2026-12-24 01:33:30 EST
**Plan:** [202612/bob\_agent\_instructions.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_agent_instructions.md)

## Description

sase-surfaces: give sections that are not quoted data their own lead-in in the swarm brief, accept note names in section headings, and reword the swarm card's Description line.

## Notes

[2026-12-24T06:33:17Z · sase-24e.1.1] PROPOSED FOLLOW-UP: no new beads needed, only corroboration of open ones hit by just check in this phase — (1) sase-21k: both tests/test_run_agent_lean_wait_contract.py sitecustomize failures reproduce on the clean base b0013198fd; (2) sase-1xh: test_admitted_run_executes_its_child_once and (3) sase-1ai: test_tui_app_import_stays_under_startup_budget (5.40s vs 5.0s) failed only under the loaded full run and passed on rerun; (4) sase-20b: with sase-bob not opened in the workspace, symvision used a stale cached clone and rejected nine valid sase-bob pragmas; opening sase-bob fixed it.

[2026-12-24T06:33:30Z · sase-24e.1.1] Swarm brief puts sections without quoted_data below the quoted task, each with a 'to follow' lead-in and its own fence; launch feedback stays last. 5292 quoted-only briefs compared byte for byte with the old builder: identical. Section headings now accept names such as From sase_bob:, From bob-cli: and From SASE:, and prose lines stay unstyled. Swarm card says 'worker rules'; its one PNG golden was updated and inspected (only that line differs). Followable-section tests cover show, read, JSON, bead page, previews, clan card and the Agents-tab preview. just check: all lint gates pass; 70009 tests passed, 4 failed, none from this change (tracked in sase-21k, sase-1xh, sase-1ai; see the note).

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-24e.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.1/README.md) | [sase-24e.1.1](sase-24e.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4465437`](https://github.com/sase-org/sase/commit/446543770fa3ac7afda250763973eb33b635f033) | feat(bead): show followable task sections as text to follow | [sase-24e.1.1](sase-24e.1.1.md) | 2026-12-24 01:35:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24e.1.1][1] | Need the phase scope and design file | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.1/README.md

<!-- sase:referenced-by:end -->
