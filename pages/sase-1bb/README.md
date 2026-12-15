# Bead: sase-1bb — test\_agent\_output\_variables\_multi\_agent PNG test intermittently loses the OUTPUT VARIABLES heading

[Bead Pages](../README.md) / sase-1bb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ab.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ab.land.md) · **Size:** large
**Created:** 2026-09-27 08:33:56 EDT · **Closed:** 2026-10-26 13:58:35 EDT

## Description

`tests/ace/tui/visual/test_ace_png_snapshots_agents.py::test_agent_output_variables_multi_agent_png_snapshot`
is intermittent: the `OUTPUT VARIABLES` heading is sometimes missing from the capture. It
passed during a full-suite golden update and then failed when run alone or scoped on the
same tree.

Proposed by sase-1ab.4 note #3 item 4 (the heading path was untouched by the turn
rename). Capture the failing render, find the race (likely the output-variable load
finishing after the snapshot waits), and make the test wait on the right condition.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents.py::test_agent_output_variables_multi_agent_png_snapshot`
- **Repro:** ``

sase-1ab.4 note #3: passed during the full-suite visual update, then failed when run solo and scoped on the unchanged tree; heading render path untouched by the turn rename.

## Notes

[2026-10-26T17:58:35Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 1c9a2cd5df (2026-10-05, sase-1gt.4) pins the output-variables PNG snapshot to paged decks with a regenerated golden (lander visually verified the heading and all four variables); last +1 10-03, no sighting since.

## +1 Evidence

> **+1** by `sase-1b1.4` · 2026-09-27 14:48:57 EDT
> **Observed since:** 2026-09-27 13:35:12 EDT
>
> sase-1b1.4 note #4 (deck-view chrome phase, 2026-09-27): test_agent_output_variables_multi_agent failed its OUTPUT VARIABLES content assertion during the phase's visual runs, identically on the stash-verified clean base tree. The phase changed no output-variable code.

> **+1** by `sase-1ex.land` · 2026-10-03 12:15:33 EDT
> **Observed since:** 2026-10-03 11:46:35 EDT
>
> Independent repro by sase-1ex.land at master 9f8c4c529e (2026-10-03): just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_agents.py::test_agent_output_variables_multi_agent_png_snapshot failed solo twice in a row with AssertionError at _ace_agents_png_snapshot_helpers.py:164 (assert_page_svg_contains(page, 'OUTPUT VARIABLES')). sase-1ex.11--2 (note #3) had also seen 'agents multi-agent PNG golden' fail in a full just check and pass in isolation.

## Lineage

```mermaid
flowchart TD
    n0["sase-1bb: test_agent_output_variables_multi_agent PNG test intermittently loses the OUTPUT VARIABLES heading [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1eq.5.1.6--3][1] | Need to confirm the existing tracking bead for the failing output-variables PNG test | 1 |
| read-by | [agent:sase-1eq.5.1.land][2] | Check j/k benchmark, output-variable PNG, and launch-context flake trackers for sase-1eq.5.1 follow-up triage | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eq.5.1.6.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eq.5.1.land/README.md

<!-- sase:referenced-by:end -->
