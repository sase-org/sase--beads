# Bead: sase-286.1.3 — Weight row in Custom Approval and \`sase bead work --weight\`

[Bead Pages](../README.md) / [sase-286.1](sase-286.1.md) / sase-286.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-286--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.md) · **Assignee:** `sase-286.1.3` · **Size:** medium
**Created:** 2026-12-29 18:30:47 EST · **Closed:** 2026-12-30 03:46:30 EST
**Plan:** [202612/role\_queue\_weights.md](https://github.com/sase-org/sase--plans/blob/main/202612/role_queue_weights.md)

## Description

panel: let the reviewer override the weight of a coder or a whole epic, and show the default that applies when the field is blank.

## Notes

[2026-12-30T08:35:05Z · sase-286.1.3] PROPOSED FOLLOW-UP: Stale sase-bob consumer checks (sase-20b) — check d9aff85f324a9f07f4d8b39263b2a73a stopped on eight external Symvision pragmas in host_completion, running_bead_claim, bead_binding and approved_launch. The same lint on a clean archive of ee7da25fdc reproduced all eight diagnostics verbatim before refreshing the linked checkout.

[2026-12-30T08:46:30Z · sase-286.1.3] Implemented Custom Approval W and epic-only bead work -W/--weight, including preview precedence, prompt overrides, monitors, resumes and agent badges. Verified 717 regression tests including real admission and follow-up claims, 35 visual tests with four reviewed PNGs rechecked locally and in UTC, prompt round trips, docs build and link checks, validation, Ruff, Mypy and git diff --check. No epic symbols. Repository check d9aff85f324a9f07f4d8b39263b2a73a stopped at eight external Symvision errors identical on clean ee7da25fdc (sase-20b). Symvision passed twice after refreshing the linked sase-bob checkout. The repository-wide test stage was not reached.

## Dependencies

- **Depends on:** [sase-286.1.2](sase-286.1.2.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [sase-286.1.4](sase-286.1.4.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-286.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-286.1.3/README.md) | [sase-286.1.3](sase-286.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ad48547`](https://github.com/sase-org/sase/commit/ad485476b94d3d610508009dd5810849f993bccc) | feat(queue): let reviewers override coder and epic launch weights | [sase-286.1.3](sase-286.1.3.md) | 2026-12-30 03:48:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-286.1.3][1] | Cross-check the panel changes and final verification requirements before closing | 2 |
| read-by | [agent:sase-286.1.4][2] | Prior phase notes needed before the unit switch | 2 |
| read-by | [agent:sase-28c][3] | Scope and status of the coder role work | 1 |
| read-by | [agent:sase-293][4] | Phase status for sase-293 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-286.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.1.4.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-28c/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-293/README.md

<!-- sase:referenced-by:end -->
