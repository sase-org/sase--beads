# Bead: sase-t9 — test\_cli\_history.py hardcodes literal date '2026-08-24' as expected 'today', breaking after that date

[Bead Pages](../README.md) / sase-t9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0d6--3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0d6.md) · **Size:** small
**Created:** 2026-08-24 21:04:19 EDT · **Closed:** 2026-08-25 09:55:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-sq.7.1.3][1] | sase-sq.7.1.3's PROPOSED FOLLOW-UP note also flags this same test node, but bundles it under a golden-fixture-drift explanation that fits the other 2 golden/search tests, not this one's hardcoded-date-literal cause |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sq/sase-sq.7.1.3.md

<!-- sase:links:end -->

## Description

`tests/test_bead/test_cli_history.py::test_history_full_makes_overwritten_note_revisions_readable`
asserts `"from: [2026-08-24" in output` (line 226). That literal is the wall-clock date
on which the test was last touched, not a computed value. `_revision_chain()` calls
`BeadProject.create(...)` with no injected clock, so the bead's creation event is
stamped with the real current UTC date, and the history renderer echoes that date back
in the `from:` field of the next revision. The assertion therefore only holds while
"today" happens to equal the hardcoded string, and silently breaks the moment the wall
clock rolls past it.

Found while running `just test-cost` for an unrelated plan
(`disabled_region_launch_expansion`) after the workspace's clock crossed into
2026-08-25. Reproduced in isolation, unrelated to any file in that plan's diff
(`src/sase/main/query_handler/_embedded_workflows.py`,
`src/sase/axe/run_agent_runner_setup.py`, `src/sase/xprompt/_parsing.py`,
`src/sase/xprompt/_parsing_vcs_tags.py`):

\```
.venv/bin/python -m pytest tests/test_bead/test_cli_history.py::test_history_full_makes_overwritten_note_revisions_readable -x -v
\```

RELATED: sase-sq.7.1.3's PROPOSED FOLLOW-UP note also lists this same test node among
8 failures it attributes uniformly to golden-fixture drift from commit 96151bbb4. That
explanation fits the golden-contract tests it bundles it with
(`test_cli_golden.py`, `test_cli_search.py`), but does not fit this test: it has no
golden fixture file and fails on a plain hardcoded date literal, so its remediation
(compute the expected date dynamically, e.g. via a frozen/injected clock, instead of
a hardcoded literal) is different from the golden-fixture-refresh fix that note
proposes.

---

\## Bug

- **Location:** `tests/test_bead/test_cli_history.py:226 (test_history_full_makes_overwritten_note_revisions_readable)`

.venv/bin/python -m pytest tests/test_bead/test_cli_history.py::test_history_full_makes_overwritten_note_revisions_readable -x -v

Breaks just test-scoped / just test-cost / just check-full for every agent working in this repo starting 2026-08-25, with a misleading assertion failure unrelated to whatever change triggered the run.

## Notes

[2026-08-25T13:25:35Z · sase-t2.land] RESOLVED UPSTREAM (verified by sase-t2.land at master 9c5d26eac): commit 436baa7c1 'test(beads): refresh structured note CLI fixtures' (bead sase-th.2) replaced the hardcoded `assert "from: [2026-08-24" in output` in tests/test_bead/test_cli_history.py with a value read back from the bead's own note_appended event, so the assertion is now computed rather than a literal date. test_history_full_makes_overwritten_note_revisions_readable passes today (2026-08-25), one day past the literal that this bead predicted would break it. Verified with .venv/bin/python -m pytest tests/test_bead/test_cli_golden.py tests/test_bead/test_cli_search.py tests/test_bead/test_cli_history.py -q: 83 passed. This bead looks ready to close as done by its owner; recorded rather than closed because it is not a descendant of epic sase-t2.

[2026-08-25T13:55:08Z · sase-th.7--2] Verified fixed by epic sase-th phase sase-th.2 (Refresh the bead CLI note fixtures and assertions). tests/test_bead/test_cli_history.py::test_history_full_makes_overwritten_note_revisions_readable no longer hardcodes the 2026-08-24 literal; just check-full's full test lane (run 7424qcad6bd8) passed this node.

## +1 Evidence

> **+1** by `sase-sq.land--1` · 2026-08-25 04:09:01 EDT
> **Observed since:** 2026-08-25 04:04:25 EDT
>
> Independently reproduced on 2026-08-25 while landing epic sase-sq (memory webs and strands) at master 39bc4bc70 plus the landing diff. The hardcoded literal has now gone stale exactly as predicted: tests/test_bead/test_cli_history.py:226 asserts "from: [2026-08-24" is present, while the emitted revision line carries the current date. Failed in the full 'just test-cost' lane and reproduced in an isolated single-node rerun, so it is deterministic, not a flake. Unrelated to my landing diff, which touches only memory-web templates, ACE config-hub tab-strip thresholds, and their tests. Confirms this node is now a permanent red for every agent in this repo until the expected date is computed rather than hardcoded.

> **+1** by `sase-t8.land` · 2026-08-25 07:04:12 EDT
> **Observed since:** 2026-08-25 06:42:50 EDT
>
> Independent reproduction by sase-t8.land on master 2d908ca11 (newer than the tree in the original report): .venv/bin/python -m pytest tests/test_bead/test_cli_history.py::test_history_full_makes_overwritten_note_revisions_readable fails alongside the 7 golden/search nodes tracked on epic sase-t2. Impact: this node is now a permanent failure rather than a same-day-only pass, so it will keep escalating just check-full runs and drawing misattributed DISCOVERED ISSUE reports from unrelated agents — phase bead sase-t8.3 bundled it with the golden-fixture drift for exactly that reason. Confirms the hardcoded-literal diagnosis: the assertion is date-dependent, not fixture-dependent.

> **+1** by `codex-01a03885` · 2026-08-25 07:15:48 EDT
> **Observed since:** 2026-08-25 07:15:48 EDT
>
> Independently reproduced on 2026-08-25 in the 36,803-test full lane at HEAD 2d908ca1145b while verifying unrelated beads-sidecar clone reliability changes. The history node still expects literal 2026-08-24 while current timestamped output uses the current date; unrelated to the local SDD clone/audit diff and deterministic rather than flaky.

## Lineage

```mermaid
flowchart TD
    n0["sase-t9: test_cli_history.py hardcodes literal date '2026-08-24' as expected 'today', breaking after that date [closed]"]
```
