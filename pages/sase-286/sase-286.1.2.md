# Bead: sase-286.1.2 — Role weights from config, kept for the whole session

[Bead Pages](../README.md) / [sase-286.1](sase-286.1.md) / sase-286.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-286--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.md) · **Assignee:** `sase-286.1.2` · **Size:** medium
**Created:** 2026-12-29 18:30:47 EST · **Closed:** 2026-12-30 02:24:58 EST
**Plan:** [202612/role\_queue\_weights.md](https://github.com/sase-org/sase--plans/blob/main/202612/role_queue_weights.md)

## Description

roles: add `queue.role_weights`, apply it when a session first becomes a coder, phase agent, or lander, and make later turns keep that weight and claim.

## Notes

[2026-12-30T07:22:30Z · sase-286.1.2] PROPOSED FOLLOW-UP: known flake sase-1ry recurred — tests/ace/tui/test_agent_archive_reader.py::test_files_dispatch_skips_active_and_workspace_fallback was the only failure of 74,082 in the scoped `just check` run 3b28fa0d84f53c57b599037b779e174c; it passed 3 of 3 alone on the same tree.

[2026-12-30T07:22:37Z · sase-286.1.2] Verified: every lint gate in run 3b28fa0d passed; 74,082 scoped tests passed with only the sase-1ry flake failing. After that run only tests/test_queue_role_weight_turns.py changed: it passed 3 of 3, and ruff, mypy, test-waits, fmt-check and symvision were rerun clean. Agents/clans/capacity-inspector screenshots: 36 unchanged. For the panel phase: a Weight field written as %q(w=...) into the coder prompt already wins (own process and in-process); resolve_turn_queue_weight also takes panel_weight. The docs precedence table in runner-slots.md still needs the Weight-field row. The host restart and retry paths now pass the role too (SASE_QUEUE_WEIGHT_ROLE).

[2026-12-30T07:24:58Z · sase-286.1.2] Closed by explicit `sase stitch create -B close` after create_commit landed ee7da25fdc ("feat(queue): give coders, phases, and landers their own weight"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-286.1.2` if more work remains.

## Dependencies

- **Depends on:** [sase-286.1.1](sase-286.1.1.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [sase-286.1.3](sase-286.1.3.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-286.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-286.1.2/README.md) | [sase-286.1.2](sase-286.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ee7da25`](https://github.com/sase-org/sase/commit/ee7da25fdccae46e080497323ff0dc8b3e1ad8ea) | feat(queue): give coders, phases, and landers their own weight | [sase-286.1.2](sase-286.1.2.md) | 2026-12-30 02:24:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-286.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-286.1.4][2] | Prior phase notes needed before the unit switch | 2 |
| read-by | [agent:sase-28c][3] | Current status before reporting | 2 |
| read-by | [agent:sase-293][4] | Phase status for sase-293 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-286.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.1.4.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-28c/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-293/README.md

<!-- sase:referenced-by:end -->
