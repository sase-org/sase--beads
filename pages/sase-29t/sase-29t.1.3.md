# Bead: sase-29t.1.3 — Ask for a role in the middle of a turn

[Bead Pages](../README.md) / [sase-29t.1](sase-29t.1.md) / sase-29t.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29t.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.plan.md) · **Assignee:** `sase-29t.1.3` · **Size:** medium
**Created:** 2026-12-30 23:09:55 EST · **Closed:** 2026-12-31 17:45:59 EST
**Plan:** [202612/worker\_role\_requests.md](https://github.com/sase-org/sase--plans/blob/main/202612/worker_role_requests.md)

## Description

request: add `sase role request`, which grows the running turn's claim when it fits and otherwise stages a next turn that waits in the queue, and tell light agents to use it.

## Notes

[2026-12-31T22:45:37Z · sase-29t.1.3] PROPOSED FOLLOW-UP: tool-run triage labels a deterministic import-budget failure KNOWN — tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails for two reasons: CPU time under load (sase-1ai) and the fixed source-byte cap. Triage matches both to sase-1ai by test name, so a real byte-cap regression got "no_new_failures" during this phase. Base has only 324 bytes of headroom, so phase agents_tab should keep new TUI-startup imports deferred.

[2026-12-31T22:45:59Z · sase-29t.1.3] Added core decide_claim_growth and `sase role request` (Granted, Staged, Already enough, Refused). The grant record lives in agent_meta.json as role_grant and ends with the turn or its monitor. All four release-blocking tests pass with real processes: two agents asking at once, four light agents on a 4-unit machine, a limit below the worker weight, and a stop while queued. An end-to-end test runs the real loop and pipe adopter. sase tool run check passes in sase (a7ff1a7a0b2112d5aadf547b7816c017) and sase-core (12a1dbe6a9aa162c68ff12f77947d3f1). Merged with sase-29t.1.2, which landed during this work.

## Dependencies

- **Depends on:** [sase-29t.1.1](sase-29t.1.1.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [sase-29t.1.4](sase-29t.1.4.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [sase-2a0.1.1](../sase-2a0/sase-2a0.1.1.md) ◐ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29t.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.3/README.md) | [sase-29t.1.3](sase-29t.1.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@642ff75`](https://github.com/sase-org/sase-core/commit/642ff754b6b11b88d01156e238b2d0333fd9e396) | feat(runner-capacity): decide whether a running claim may grow | [sase-29t.1.3](sase-29t.1.3.md) | 2026-12-31 17:47:08 EST |
| sase | [`ca6fea1`](https://github.com/sase-org/sase/commit/ca6fea19b41d73f6e698106d33db52ebf0c8cd53) | feat(roles): add \`sase role request\` so a running agent can ask for a heavier role | [sase-29t.1.3](sase-29t.1.3.md) | 2026-12-31 17:48:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29t.1.3][1] | Check for notes or changes before closing | 2 |
| read-by | [agent:sase-29t.1.4][2] | See what the request phase landed and left | 1 |
| read-by | [agent:sase-29t.1.5][3] | Prior phase notes for the switch phase | 2 |
| read-by | [agent:sase-29y][4] | Check phase status, notes, and whether it covers the stale dev checkout | 1 |
| read-by | [agent:sase-2a0.cld][5] | State of the request phase that the role line must agree with | 2 |
| read-by | [agent:sase-2a0.final][6] | Landed wire names for roles and grants | 1 |
| read-by | [agent:sase-2a0.gem][7] | Check phase 3 (sase role request) notes/status | 1 |
| read-by | [agent:sase-2a0.grk][8] | See which role phases are in progress before the role-queue design depends on them | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.1.5.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29y/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.cld/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.final/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.gem/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.grk/README.md

<!-- sase:referenced-by:end -->
