# Bead: sase-28g — \`%q:80%\` is silently read as a budget of 80 units

[Bead Pages](../README.md) / sase-28g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.hypnos.sase-28f](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.hypnos.sase-28f/README.md) · **Size:** small
**Created:** 2026-12-29 22:06:44 EST

## Description

`%q:80%` is accepted as `%q:80`. The colon-argument character class in `_DIRECTIVE_PATTERN` (`src/sase/macro/_directive_types.py`) does not include `%`, so the scan ends at `80`. The launch gets a budget of 80 capacity units, and the leftover `%` stays in the prompt text sent to the model. No error is shown.

The parenthesized form `%q(80%)` passes `80%` through to the Rust contract, so only the colon form is silent.

Suggested fix: report an error when a `%queue` / `%q` colon value is followed directly by `%`, and name the `<M>x` form in the message (`0.8x`). Check that the editor diagnostics in sase-core agree.

---

\## Bug

- **Location:** `src/sase/macro/_directive_types.py (_DIRECTIVE_PATTERN)`

extract_prompt_directives("%q:80% go") returns the prompt "% go" with queue_capacity 80 on sase 0.20.0.

The launch ignores the limit its author wanted, and a stray % reaches the model.

## Lineage

```mermaid
flowchart TD
    n0["sase-28g: `%q:80%` is silently read as a budget of 80 units [open]"]
```
