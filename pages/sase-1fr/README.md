# Bead: sase-1fr — Remaining super-chained on\_mount/\_on\_mount handlers outside the prompt re-run parent mount bodies

[Bead Pages](../README.md) / sase-1fr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ex.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ex.land.md) · **Size:** medium
**Created:** 2026-10-03 12:17:22 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ex.6][1] | Same defect class fixed for PromptTextArea with cooperative hooks; reuse its pattern and test_prompt_mount_dedup |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ex/sase-1ex.6.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/ace/tui/command_line/input.py:254; src/sase/ace/tui/widgets/filter_bar.py:457; src/sase/ace/tui/modals/axe_entry_editor_rendering.py:146,180`

Grep for super-chained Textual-dispatched handlers outside the prompt text area: `rg -n 'super\(\)\.on_mount\(\)|super\(\)\._on_mount\(|getattr\(super\(\), "on_mount"' src/sase/ace/tui`. At master 9f8c4c529e it finds:
- src/sase/ace/tui/command_line/input.py:254 (`getattr(super(), "on_mount", None)` chain);
- src/sase/ace/tui/widgets/filter_bar.py:457 (`super()._on_mount(event)` inside `_on_mount`);
- src/sase/ace/tui/modals/axe_entry_editor_rendering.py:146 and :180 (`super().on_mount()` in `on_mount`).
Textual dispatches each class's own on_mount/_on_mount once along the MRO, so each super call re-runs the parent body. To confirm, instrument a parent body with a counter and mount the widget once: the count exceeds 1.


Parent mount bodies run more than once per mount. That wastes mount time, and any non-idempotent body work (timers, workers, listeners, accent application) can double. sase-1ex.6 measured the same pattern on PromptTextArea at 136 body runs instead of 16, about 40 ms per prompt open, and fixed it there with cooperative hooks dispatched once (see `_line_rendering.py` and tests/ace/tui/widgets/test_prompt_mount_dedup.py). Recorded by sase-1ex.6 and re-proposed by sase-1ex.12 (note #7) as the plan-required follow-up "remaining on_mount doubling outside the prompt". Root cause: the same super-chaining defect as sase-1ex.6, now at these sites.

## Lineage

```mermaid
flowchart TD
    n0["sase-1fr: Remaining super-chained on_mount/_on_mount handlers outside the prompt re-run parent mount bodies [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1eq.5.1.land][1] | Check whether FrontmatterPanel on_mount NoMatches is the super-chained on_mount root cause | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eq.5.1.land/README.md

<!-- sase:referenced-by:end -->
