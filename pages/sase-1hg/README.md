# Bead: sase-1hg — Parenthesized %auto(...) silently drops named args and fails open to full bare-%auto automation

[Bead Pages](../README.md) / sase-1hg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.41.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.41.final/README.md) · **Size:** medium
**Created:** 2026-10-07 15:21:29 EDT · **Closed:** 2026-10-08 14:58:23 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/auto_p0_safety_tales.md][1] | The grammar phase lands the fail-closed %auto grammar |
| related | [bead:sase-1hh][2] | Same %auto contract drift; fixing D1 parsing and the D3/D4 doc truth should land consistently |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/auto_p0_safety_tales.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hh/README.md

<!-- sase:links:end -->

## Description

Parenthesized `%auto(...)` / `%a(...)` silently drops every named argument and extra
positional, so a prompt that *looks* like it restricts automation is extracted as bare
`%auto`, which is full automation: tale plans approved and archived, epic plans approved
and launched, and questions auto-answered with the first option.

Root cause: the generic directive collector (`src/sase/macro/_directive_collect.py`)
parses named args, but `%auto` has no paren-specific handler. `resolve_auto_mode` /
`resolve_auto_argument` (`src/sase/macro/_directive_values.py`) only ever see the first
positional, or nothing. Rust editor metadata advertises only colon/bare/plus forms for
`auto`, so these forms are undocumented, yet they are accepted and fail open instead of
being rejected.

Observed on master 142636c528 with the installed sase interpreter and the workspace `src`
first on `sys.path`, calling `sase.macro.directives.extract_prompt_directives`:

    '%auto(plan=ask, questions=ask)' -> auto_enabled=True mode='plan' argument=None
    '%a(epic=ask)'                   -> auto_enabled=True mode='plan' argument=None
    '%auto(sudo=approve)'            -> auto_enabled=True mode='plan' argument=None
    '%auto(plan, epic)'              -> auto_enabled=True mode='plan' argument='plan'
    '%auto:off'                      -> auto_enabled=True mode='off'  argument='off'

Expected: extraction raises a DirectiveError for any named argument, any extra
positional, or a mixed `%auto:x(...)` form on `%auto`/`%a`, until such forms have real
semantics. The Python extractor, the Rust typed launch extractor, editor directive
metadata, and the macro LSP should agree. Add a regression test in
`tests/test_directives_flags.py`.

Related, but separable (decide in the same change or leave to the %auto redesign):
`%auto:off` enables automation with an opaque `off` argument. Plan gates then fail
mid-run with `invalid_auto_argument`, while question gates still auto-answer, because
`user_question_gate_spec` only receives a bool. Failing unknown colon values at launch
would also fix this, but it changes the documented "opaque argument reaches the
adapter" contract in `docs/macros.md`.

Context: consolidated %auto research,
research:202610/auto_directive_autonomy_policy/auto_directive_autonomy_policy__final.md
(defects D1/D2).

---

\## Bug

- **Location:** `src/sase/macro/_directive_collect.py, src/sase/macro/_directive_values.py (resolve_auto_mode/resolve_auto_argument)`

python: extract_prompt_directives('%auto(plan=ask, questions=ask)\nx') returns auto_enabled=True, auto_mode='plan', auto_argument=None (same for '%a(epic=ask)')

Any user or generated prompt that tries to narrow %auto with keyword syntax silently gets maximal gate automation: tale plans approved and archived, epic plans approved and launched (clan fan-out), questions auto-answered.

## Notes

[2026-10-08T18:58:23Z · sase-1id.1--1] Fail-closed %auto grammar shipped: every probe row (named args, parenthesized forms, extra positionals, unknown colon values) raises DirectiveError in Python and invalid-auto in Rust; %auto/%a/+/:true/:plan/:tale/:epic unchanged; :manual/:off mean Manual; LSP errors on paren forms. Verified: 160 passed across test_auto_grammar_parity, test_directives_flags, test_directive_edit, test_macro_directive_completion_parity; sase-core lib 215 agent_launch + 118 directive + 23 auto tests pass.

## References

- file:explicit:af989148b8fed332b0e253ae

## Lineage

```mermaid
flowchart TD
    n0["sase-1hg: Parenthesized %auto(...) silently drops named args and fails open to full bare-%auto automation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1l5][1] | Status of %auto improvement work for research report | 1 |
| read-by | [agent:research.0l.cld][2] | Check status of %auto P0 defect beads before UX design | 1 |
| read-by | [agent:research.0m.cld][3] | Check status of the %auto P0 defect beads filed by the autonomy policy research before recommending epics | 1 |
| read-by | [agent:research.0m.final][4] | Check whether the D1/D2 fail-closed bug scope already covers the Rust typed launch extractor and editor metadata | 2 |
| read-by | [agent:research.0m.grk][5] | Need D1/D2 bug bead status and description for epic-split research | 1 |
| read-by | [agent:sase-1id.1--1][6] | Need task scope before closing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1l5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0l.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1id.1.md

<!-- sase:referenced-by:end -->
