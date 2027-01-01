# Bead: sase-2b1 — Composer NORMAL mode: unsupported Vim prefixes (", m, q, @, \`, ') let their argument key run, which can type into the draft

[Bead Pages](../README.md) / sase-2b1

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2ay](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ay/README.md) · **Size:** small
**Created:** 2027-01-01 14:18:44 EST

## Description

In NORMAL mode, the prompt composer does not know about Vim's argument-taking prefixes
`"`, `m`, `q`, `@`, `` ` `` and `'`. The prefix is swallowed as an unknown key, and the
key after it then runs as its own command. When that key is `a`, `i`, `o`, `s` or `c`,
the composer enters INSERT mode and the rest of the sequence is typed into the draft.

Root cause: `_handle_normal_edit_key` in `_vim_normal_editing.py` returns False for
these keys and `VimTextArea._swallow_unhandled_vim_key` drops only that one key. Nothing
waits for the argument, unlike the supported prefixes, which set `_pending_keys`.

Suggested fix: treat these prefixes as pending prefixes that consume exactly one more
key and do nothing. Supporting registers, marks or recordings is out of scope.

---

\## Bug

- **Location:** `src/sase/ace/tui/widgets/_vim_normal_editing.py (_handle_normal_edit_key) and vim_text_area.py (_swallow_unhandled_vim_key)`

In a PromptInputBar holding `one two`, press Escape, move to column 0, then type `"ayiw`. Expected: no change. Actual on 19a725486e: the composer is in INSERT mode and the draft is `oyiwne two`. `maxy` gives `oxyne two`. `qa`, `@a`, and a backtick or quote followed by `a` also enter INSERT.

Anyone with Vim habits for registers, marks or recordings gets stray text in a prompt without noticing.

## Lineage

```mermaid
flowchart TD
    n0["sase-2b1: Composer NORMAL mode: unsupported Vim prefixes (\", m, q, @, `, ') let their argument key run, which can type into the draft [open]"]
```
