# Bead: sase-259.1.3 — Stop offering fragments of longer words

[Bead Pages](../README.md) / [sase-259.1](sase-259.1.md) / sase-259.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-259.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-259.plan.md) · **Assignee:** `sase-259.1.3` · **Size:** small
**Created:** 2026-12-26 18:09:54 EST · **Closed:** 2026-12-26 22:17:02 EST
**Plan:** [202612/gate\_copy\_panel.md](https://github.com/sase-org/sase--plans/blob/main/202612/gate_copy_panel.md)

## Description

detector: Fix the reference boundary check in the sase-core copy detector and move the sase pin, which improves both the gate and question panels.

## Notes

[2026-12-27T03:16:31Z · sase-259.1.3] PROPOSED FOLLOW-UP: question-copy detector keeps a closing square bracket or brace on refs — "See [plan:202611/example.md] now." offers "plan:202611/example.md]" and the brace form does the same; trim_sentence_punctuation in sase-core question_copy/detect.rs only trims an unmatched ")". Existed before this phase, reproduced through the facade.

[2026-12-27T03:16:38Z · sase-259.1.3] PROPOSED FOLLOW-UP: known flake sase-1vv recurred — identical_revalidate_is_cheaper_than_cold_decode failed once in sase-core ToolRun ad838d82c53a7d70dacc744ca7f06475 (warm 44.5ms vs cold 32.1ms), passed alone and in the next full check on the same tree.

[2026-12-27T03:16:44Z · sase-259.1.3] PROPOSED FOLLOW-UP: known flake sase-1rv recurred — test_pane_grid_properties::test_outputs_stay_valid hit the Hypothesis too_slow health check in sase ToolRun 92c7a89f125ed5c6c5740a249d5752a6 (2 inputs in 1.11s), the only failure among 71040 passes; passed on rerun of the module on the same tree.

[2026-12-27T03:16:50Z · sase-259.1.3] PROPOSED FOLLOW-UP: just check gives a misleading symvision failure when sase-bob is not opened in the workspace — it reports "external repository does not reference symbol" for six pragmas instead of saying the checkout is missing (ToolRun d1229ae0be3bee848aa9f98df839e654); passes after sase repo open sase-bob.

[2026-12-27T03:17:02Z · sase-259.1.3] Refs preceded by . : / or ~ are no longer offered by the sase-core question_copy detector; the public artifact_ref scanner and the limit of five are unchanged. Verified: Rust tests for both real examples, every rejected character and the forms that stay; full sase-core check green (ToolRun e91f622ffcbab322b460a2f1055fa287); facade tests pass against the real extension built from this change; sase check (ToolRun 92c7a89f125ed5c6c5740a249d5752a6) passed every stage except one known load flake, sase-1rv, which passes on rerun. sase-core-revision.txt is left for the host to move when it commits both repos.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-259.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.3/README.md) | [sase-259.1.3](sase-259.1.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@cf51727`](https://github.com/sase-org/sase-core/commit/cf51727fe7048d0cb6539af399ce2b936e961578) | fix(question-copy): reject refs that start inside a longer word | [sase-259.1.3](sase-259.1.3.md) | 2026-12-26 22:18:07 EST |
| sase | [`002968c`](https://github.com/sase-org/sase/commit/002968c3c00bdd25abcac819ac76a0e858221f28) | fix(copy): stop offering fragments of longer words as copy values | [sase-259.1.3](sase-259.1.3.md) | 2026-12-26 22:19:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-259.1.3][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.3/README.md

<!-- sase:referenced-by:end -->
