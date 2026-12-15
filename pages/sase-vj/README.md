# Bead: sase-vj — Colon-form %wait comma-space lists are truncated by the runtime parser

[Bead Pages](../README.md) / sase-vj

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0g2--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0g2.md) · **Size:** medium
**Created:** 2026-08-29 09:42:49 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-rj][1] | The mismatch lives in the directive completion surface that epic sase-rj owns, but the runtime-parser product choice is separate from the replacement-range fix |
| related | [bead:sase-sr][2] | Both are directive/xprompt grammar divergence defects; this task is the wait colon list parser mismatch rather than the scanner quoting and nesting work |
| related | [bead:sase-ss][3] | Both involve stale assumptions in colon-form directive argument handling, but this task is about comma-space wait lists being offered then runtime-truncated |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-rj/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sr/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ss/README.md

<!-- sase:links:end -->

## Description

Completion currently offers comma-space target lists such as `%wait:planner, coder`, but the runtime colon-directive parser stops at the first whitespace and waits on `planner` only. Either the runtime grammar should accept `, ` inside colon-form wait lists or completion should stop offering that shape.

---

\## Bug

- **Location:** `src/sase/xprompt/_directive_types.py _DIRECTIVE_PATTERN; src/sase/ace/tui/widgets/_directive_completion_tokens.py; sase-core crates/sase_core/src/editor/directive.rs`

.venv/bin/python -c "from sase.xprompt.directives import extract_prompt_directives; print(extract_prompt_directives('%wait:planner, coder')[1].wait)" prints ['planner'] instead of ['planner', 'coder'].

The prompt input and LSP can lead users to believe they are waiting on multiple agents, while launch/runtime behavior silently waits on only the first target.

## Lineage

```mermaid
flowchart TD
    n0["sase-vj: Colon-form %wait comma-space lists are truncated by the runtime parser [closed]"]
```
