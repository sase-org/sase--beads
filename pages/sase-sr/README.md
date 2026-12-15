# Bead: sase-sr — Python and Rust xprompt argument scanners still disagree on quoting, escapes, and bracket nesting

[Bead Pages](../README.md) / sase-sr

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-sn.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-sn.land/README.md) · **Size:** large
**Created:** 2026-08-24 09:54:38 EDT · **Closed:** 2026-09-18 12:14:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-sn][1] | Epic sase-sn shared the [[...]] closing rule and the + decoding across these same six scanners and deliberately left quoting, escapes, and bracket nesting divergent |
| related | [bead:sase-ss][2] | Both stem from stale assumptions about the shared argument grammar; sase-ss must not re-diverge the scanners sase-sr unifies |
| related | [bead:sase-vj][3] | Both are directive/xprompt grammar divergence defects; this task is the wait colon list parser mismatch rather than the scanner quoting and nesting work |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sn/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ss/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vj/README.md

<!-- sase:links:end -->

## Description

Six xprompt/directive argument scanners implement overlapping but divergent
dialects of one grammar. Epic sase-sn unified only the `[[...]]` text-block
closing rule and the `+`-to-space decoding across them, and deliberately left
quoting, escape handling, and bracket nesting divergent (see the epic plan's
"Out of scope" section and the PROPOSED FOLLOW-UP note on sase-sn.5). The
result is that the launcher, the ACE editor, the LSP diagnostics, and the
fan-out planner can still each reach a different conclusion about the same
prompt.

Verified divergence (2026-08-24, sase master 1907346f8, sase-core-rs 0.31.11):
Rust parses a bare apostrophe in a `%clan` argument correctly; Python raises.

Single quotes: Python `_top_level_delimiter_positions` and
`_find_matching_delimiter_for_args` treat `'` as a string quote even in free
prose; the Rust `agent_launch` parsers track only backtick and `"`. An
unbalanced `'` therefore swallows every following separator on the Python side.

Backticks: `editor::directive::QuoteState` and the `agent_launch` parsers treat
`` ` `` as a quote; `editor::xprompt_args::ArgScanner` and both Python scanners
do not.

Escapes: only `alt_inspect._top_level_offsets` honors `\` escapes; no Rust
scanner does.

Bracket nesting: `find_matching_paren_for_args` and the `agent_launch` parsers
track `([{`/`)]}` depth, but `_top_level_delimiter_positions` does not, so
`#f(outer (a, b) c)` splits into two arguments while the enclosing paren match
sees one.

These are one defect, not four: each scanner's rule is only meaningful relative
to the others, and fixing any one in isolation increases divergence. The
remediation is a single shared quoting-and-nesting definition applied to all six
scanners in both repos, mirroring how sase-sn shared the text-block rule via
`find_text_block_close_for_args` (Python) and `crates/sase_core/src/xprompt_text_block.rs`
(Rust), with the shared `tests/fixtures/xprompt_args_corpus.json` extended to
cover the new cases.

This changes existing parses, so it needs a planning handoff rather than a
direct edit.

---

\## Bug

- **Location:** `src/sase/xprompt/_parsing_args.py, src/sase/xprompt/alt_inspect.py, sase-core crates/sase_core/src/editor/xprompt_args.rs, crates/sase_core/src/editor/directive.rs, crates/sase_core/src/agent_launch/mod.rs`

\## Repro

Run from a sase workspace after `just install`:

\```bash
./.venv/bin/python -c "
from sase.agent.multi_prompt_reference_directives import extract_static_clan_directive
seg = \"%clan(research.x, summary=don't stop, tribe=research)\nbody\"
print(extract_static_clan_directive(seg))
"
\```

Python raises:
`DirectiveError: Malformed %clan(...) directive: missing closing ')'.`

The identical prompt parses correctly through the Rust core:

\```bash
./.venv/bin/python -c "
import sase_core_rs as c
p = \"%clan(research.x, summary=don't stop, tribe=research)\nbody\"
u = c.plan_typed_launch_units(p, 'multi_prompt', 'sase')['units'][0]['payload']
print(u['clan'], u['clan_tribe'], repr(u['clan_summary']))
"
\# research.x research \"don't stop\"
\```

Nested-paren asymmetry, same tree:

\```bash
./.venv/bin/python -c "
from sase.xprompt._parsing_args import parse_args
print(parse_args('outer (a, b) c'))   # (['outer (a', 'b) c'], {}) -- expected one argument
print(parse_args(\"it's fine, b\"))    # ([\"it's fine, b\"], {}) -- expected two arguments
"
\```


\## Impact

A prompt whose directive argument contains a bare apostrophe fails at launch on
the Python path with a misleading "missing closing ')'" error, while the Rust
typed-launch planner accepts it. Users writing ordinary English prose in a
`%clan` summary, an `%alt` branch, or an xprompt argument hit this. Epic sase-sn
reduced the blast radius (prose routed through a correctly delimited `[[...]]`
text block is now inert), so this is a correctness and consistency defect rather
than a frequent launch blocker.

## Lineage

```mermaid
flowchart TD
    n0["sase-sr: Python and Rust xprompt argument scanners still disagree on quoting, escapes, and bracket nesting [closed]"]
```
