# Bead: sase-1h1 — TUI macro-arg detection picks the wrong input after a quoted comma and opens no menu after a quoted paren

[Bead Pages](../README.md) / sase-1h1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1g4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1g4.land.md) · **Size:** large
**Created:** 2026-10-05 20:22:02 EDT · **Closed:** 2026-10-08 11:55:15 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/close_top_ten_impact_task_beads.md][1] | Rank 7. TUI macro-arg detection uses sase-core structural spans. |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/close_top_ten_impact_task_beads.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/ace/tui/widgets/_macro_arg_assist_detection.py`

Proposed by sase-1g4.3 note #4 (epic sase-1g4) and filed by the sase-1g4 land agent. TUI macro-argument detection picks the active input by splitting the argument body on raw commas and stopping at the first `)`, ignoring quoting. `_colon_active_input_index` uses `value.count(",")`, and `_paren_active_input_index`, `_selected_positional_values` and `_used_named_arg_names` use `body.split(",")` and `")" in body`. This logic dates from a295e0313c / 762736fd68 (June-July 2026), so it predates sase-1g4.

Repro on master abcfedc31d, with macro `m` taking inputs `note: line`, `env: enum staging|prod`, `flag: bool`, and calling `detect_macro_arg_completion_at_cursor(text, len(text), [entry])`:
- `#m:x,` gives macro_arg_value for `env`, which is correct.
- `#m:"a,b",` gives macro_arg_value for `flag`, which is wrong: the binder reads `"a,b"` as one positional value, so the cursor is on `env`.
- `#m("a)b",s` gives None: the quoted `)` ends detection and no menu opens.

Fix direction: take the active input, the selected values and the used names from sase-core's structural argument parsing instead of Python string splitting. One option is the `macro_argument_spans` binding: its spans already carry quoted values as single `arg_value` spans plus `(`/`,`/`)` delimiter spans. Another is the core completion-context builder that the LSP and the golden fixture corpus (`macro_arg_choice_completion.json`) use. Add quoted-comma and quoted-paren cases to the mirrored golden fixtures.


Prompt-bar value menus for enum, bool, and model arguments open for the wrong input (or not at all) whenever an earlier argument is a quoted value containing , or ); the TUI disagrees with the runtime binder and the LSP.

## Notes

[2026-10-08T15:55:15Z · sase-1i5.5--1] Fixed via phase sase-1i5.5: TUI macro-arg detection now derives active input/selected values/used names/clause bounds/paren-close from sase-core macro_argument_spans; quote-aware paren close in sase-core trigger_context.rs; 3 mirrored golden cases both repos. Repro verified: #m:x,->env, #m:"a,b",->env selected{a,b}, #m("a)b",s opens menu (was None). 53 passed in 4 macro-arg pytest files; sase-core macro_arg 19 + trigger_context 6 + completion 154 passed. sase check 7a71c18e FAILED only on 2 base-identical pre-existing failures (recorded as follow-ups on sase-1i5.5); sase-core check bb94c264 FAILED only on 1 base-identical pre-existing bead_read_parity test.

## Lineage

```mermaid
flowchart TD
    n0["sase-1h1: TUI macro-arg detection picks the wrong input after a quoted comma and opens no menu after a quoted paren [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3y.cdx][1] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][2] | Audit of task beads created in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][3] | Audit recently created task beads for 48h impact ranking | 1 |
| read-by | [agent:sase-1i5.5--1][4] | check task bead state before closing per phase scope | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1i5.5.md

<!-- sase:referenced-by:end -->
