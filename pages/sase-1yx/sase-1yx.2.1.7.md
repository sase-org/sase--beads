# Bead: sase-1yx.2.1.7 — Bead-wait docs describe cross-project routing

[Bead Pages](../README.md) / [sase-1yx.2.1](sase-1yx.2.1.md) / sase-1yx.2.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.md) · **Assignee:** `sase-1yx.2.1.7` · **Size:** small
**Created:** 2026-12-15 16:01:37 EST · **Closed:** 2026-12-15 19:37:09 EST
**Plan:** [202612/rails\_reboot\_and\_gate\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/rails_reboot_and_gate_fixes.md)

## Description

bead-wait-docs: correct every doc that says `bead=` waits read only the waiter's own store; full IDs route to their owning enabled project.

## Notes

[2026-12-16T00:36:49Z · sase-1yx.2.1.7] PROPOSED FOLLOW-UP: [flake] tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads — already tracked by sase-1v2. In this phase it failed in the escalated full scoped lane (pump-free task sase-agents-session-previews still running after 8s, host load ~40) and once in isolation (leaked FinalizerInventoryWorkerResult), then passed once on the clean base tree and 3/3 times with the docs-only diff; no new bead needed.

[2026-12-16T00:36:56Z · sase-1yx.2.1.7] PROPOSED FOLLOW-UP: [bug] TUI wait-row bead status ignores cross-project routing — src/sase/ace/tui/models/agent_wait_beads.py resolves waited-bead statuses only via bead_statuses_for_project(<waiter project>), so a %wait(bead=<full ID from another enabled project>) row shows an unknown status even though wait_checks/the runner route it to the owner store (src/sase/bead/wait_status.py). Route full IDs through the same owner-aware snapshot policy for display.

[2026-12-16T00:37:09Z · sase-1yx.2.1.7] Confirmed in src/sase/bead/wait_status.py (closed_bead_ids_for_waits, used by wait_checks and the runner's run_agent_wait_deps): shorthand bead= IDs keep the waiter's project scope; full IDs not closed locally route via enabled-project snapshots to the owning store; ambiguous/missing/unavailable keeps the waiter parked; owner projects get a beads sync hint. Fixed the stale claims in docs/reference/macros/directive-launch.md (dropped 'own project bead store' and the bead 'cross-project lookup' exclusion), directive-syntax.md ('a bead in this project'), and automation/scheduler-default-routines.md (wait_checks read only the waiter's store). Wording matches bead-work.md. The generated directives.md row comes from sase-core editor/directive/metadata.rs ('Wait until this bead is closed'); it makes no own-store claim, so it is unchanged. Greps of docs/, src/sase (help text, default_config.yml, macro skills), sase/memory, and sase-core find no remaining own-store-only claim. sase tool run check 70150591: every lint stage plus 'docs (build + links)' passed; the escalated test lane had 66351 passed and 1 failed, the known flake sase-1v2 (passed on the clean tree and 3/3 reruns with this diff; recorded as a PROPOSED FOLLOW-UP).

## Dependencies

- **Blocks:** [sase-1yx.2.1.8](sase-1yx.2.1.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.7/README.md) | [sase-1yx.2.1.7](sase-1yx.2.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d579004`](https://github.com/sase-org/sase/commit/d579004b2c7f5ac5d2c91a8078773d9311c215cd) | docs(wait): describe cross-project routing for bead= waits | [sase-1yx.2.1.7](sase-1yx.2.1.7.md) | 2026-12-15 19:38:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6y.cdx][1] | Recheck recurring master-gate failures, recently completed launch and data-protection scopes, and active recovery phase coverage | 1 |
| read-by | [agent:sase-1yx.2.1.5][2] | See sibling phase statuses | 1 |
| read-by | [agent:sase-1yx.2.1.7][3] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yx.2.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.7/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md

<!-- sase:referenced-by:end -->
