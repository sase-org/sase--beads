# Bead: sase-1yx.10.1.2 — bob-cli · sparse gate\_id key and --gate-id flag on Agent Notes

[Bead Pages](../README.md) / [sase-1yx.10.1](sase-1yx.10.1.md) / sase-1yx.10.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.10.md) · **Assignee:** `sase-1yx.10.1.2` · **Size:** medium
**Created:** 2026-12-19 00:45:57 EST · **Closed:** 2026-12-19 01:40:01 EST
**Plan:** [202612/bob\_loop\_epic5\_delight.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic5_delight.md)

## Description

bob-cli-gate-key: add additive sparse dispatch key gate_id to Agent Note v1 and writer-pinned -g/--gate-id flag to bob agents update -O dispatch with strict inert ID validation, automatic clear when leaving needs_you, refusal on non-needs_you states, concise docs/agents.md update under the 6,000-word cap, and Rust tests.

## Notes

[2026-12-19T06:39:19Z · sase-1yx.10.1.2] PROPOSED FOLLOW-UP: bob-cli catalog count tests still expect 133 entries while HEAD ba7af268 has 134 (`native::catalog::tests::document_shape`, `catalog::protocol_1_parses_with_schema_version_one`); reproduced on a clean stash of this tree; not caused by additive --gate-id. sase-20l album choice-rules failures did not reproduce (`envelope_examples_parse_for_the_span_phase` passed).

[2026-12-19T06:39:35Z · sase-1yx.10.1.2] PROPOSED FOLLOW-UP: just docs-check strict Zensical fails on generated docs/reference/cli/bank.md:427 link to ../../tasks.md (page missing); same Related block is on HEAD; docs/agents.md official count_words is 5821/6000 after this phase.

[2026-12-19T06:40:01Z · sase-1yx.10.1.2] Landed additive sparse gate_id after report_artifact plus writer-pinned -g/--gate-id on bob agents update -O dispatch. Validated charset 1-128 [A-Za-z0-9._:-], empty clears, non-empty refused unless effective state is needs_you (invalid_value, exit 2, no write), auto-clear when leaving needs_you, no timeline noise. cargo fmt --check, clippy workspace, cargo test --lib native::agents (109), cargo test --lib kinds::tests (3), cargo test --test cli agents (51) all green including gate_id lifecycle/help. docs/agents.md count_words 5821/6000. just check still red only on pre-existing catalog 134-vs-133 (clean HEAD) and docs-check bank.md tasks.md Zensical; sase-20l album failures did not reproduce. No leftover --epic-symbol entries.

## Dependencies

- **Blocks:** [sase-1yx.10.1.4](sase-1yx.10.1.4.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [sase-1yx.10.1.5](sase-1yx.10.1.5.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [sase-1yx.10.1.6](sase-1yx.10.1.6.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.10.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.2/README.md) | [sase-1yx.10.1.2](sase-1yx.10.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.10.1.2][1] | Confirm PROPOSED FOLLOW-UP notes landed before close | 5 |
| read-by | [agent:sase-1yx.10.1.5][2] | Verify prerequisite phase 2 completion details | 1 |
| read-by | [agent:sase-1yx.10.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.land/README.md

<!-- sase:referenced-by:end -->
