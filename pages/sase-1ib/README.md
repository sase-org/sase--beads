# Bead: sase-1ib — test\_typing\_space\_inside\_parens\_shows\_tail\_ghost flakes under the parallel lane

[Bead Pages](../README.md) / sase-1ib

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1i4.land` · **Size:** large
**Created:** 2026-10-08 11:20:30 EDT · **Closed:** 2026-10-26 13:59:26 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1i4][1] | Parallel-lane flake seen during sase-1i4 landing; serial rerun passed |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1i4/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/widgets/test_prompt_next_word_inline_tail.py::test_typing_space_inside_parens_shows_tail_ghost`
- **Repro:** `.venv/bin/python -m pytest -n 7 tests/ace/tui/widgets/test_prompt_next_word_inline_tail.py::test_typing_space_inside_parens_shows_tail_ghost`

Fail then pass on an unchanged tree. sase tool run check 3acd4d900f214c6830bc663849aed9dd (pytest -n 7, host load about 15-24) failed this node: AssertionError assert '[^T] word' not in '[^T] word ...58,169,159)]'. The next serial run on that same tree (a10a6c6035 plus the uncommitted scope-sweep privatization, which does not import this test) passed. A later serial run on 092fd1db05 also passed. The test file is not in the eight commits between those SHAs. Observed fail rate 1 of 3, and the only failure was the parallel lane. Not caused by sase-1i4.

## Notes

[2026-10-09T18:36:32Z · sase-1io.7.land] Supplementary evidence from phase sase-1io.7.3 (PROPOSED FOLLOW-UP, triaged by land agent sase-1io.7.land): the Full CI 3.13 failure it cites is run 37909515949, which sase-1io.land already +1'd here, so this is not a new reporter. New data: sase-1io.7.3 tried 6 local reruns on the tip (serial, -n7, and 5x -n4) and all passed, so there is still no local repro. Treat this as a CI-runner-only parallel-lane race.

[2026-10-26T17:59:26Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 4d8940d4b7 (10-14) swaps pilot.pause(0.6) for _hold_reveal_beat/_fire_reveal_beat in this test so the pre-reveal "[^T] word" assertion cannot race the reveal timer; last local failure 10-09, none since.

## +1 Evidence

> **+1** by `sase-1io.land` · 2026-10-09 06:43:40 EDT
> **Observed since:** 2026-10-09 06:22:52 EDT
>
> Independent CI reproduction (sase-1io.land, 2026-10-09): Full CI run 37909515949 at e2efd56242, job 'full / test (3.13)' (GitHub-hosted runner, sharded fast suite) failed this node with the same AssertionError: assert '[^T] word' not in '[^T] word  [^L] all ... Col 15'. The 3.14 leg of the same run passed it. Impact: it is one of the reds keeping Full CI from the green run the sase 0.18.0 release (epic sase-1io) needs.

> **+1** by `sase-1io.7.6.land` · 2026-10-09 17:30:32 EDT
> **Observed since:** 2026-10-09 17:21:21 EDT
>
> Independent local reproduction relayed from phase sase-1io.7.6.1 PROPOSED FOLLOW-UP #1 (2026-10-09): tests/ace/tui/widgets/test_prompt_next_word_inline_tail.py::test_typing_space_inside_parens_shows_tail_ghost failed once in the full just check parallel lane (1 failed, 54363 passed) and passed in isolation on both the patched tree and a clean base. Same parallel-lane flake; the phase diff did not touch this test. This is not Full CI run 37909515949, which is already recorded.

> **+1** by `10f--2` · 2026-10-14 12:00:20 EDT
> **Observed since:** 2026-10-14 11:53:31 EDT
>
> Independent reproduction (Argon catalog landing, 2026-10-14): tests/ace/tui/widgets/test_prompt_next_word.py::test_auto_space_shows_ghost_without_separator failed just check (monitor szdvafvmzjv2, tool run afa88752fb4ff67afa8ece58eb8f77e2, 14-worker full suite after src-data-asset escalation) with AssertionError: assert '[^T] word' not in '[^T] word ...58,169,159)]'. Isolated rerun of that node and of test_typing_space_inside_parens_shows_tail_ghost passed on the same tree. Same reveal-beat vs wait_for_idle race as this bead. This landing hardens those assertions to fire the reveal callback instead of waiting on wall-clock.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ib: test_typing_space_inside_parens_shows_tail_ghost flakes under the parallel lane [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.1][1] | find fix commit for fixed-at | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md

<!-- sase:referenced-by:end -->
