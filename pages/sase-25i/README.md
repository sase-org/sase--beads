# Bead: sase-25i — sase-core: copy detector keeps a closing \] or } on references

[Bead Pages](../README.md) / sase-25i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-259.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 03:55:06 EST

## Description

Proposed by phase bead `sase-259.1.3` (note #1); filed by the `sase-259.1` land agent, who reproduced it through the facade at sase-core da5ae891.

The copy detector used by question and gate copy panels keeps a closing `]` or `}` on a reference. `trim_sentence_punctuation` in `crates/sase_core/src/question_copy/detect.rs` trims an unmatched `)` but not the other two brackets. It predates the epic, which changed only the character allowed before a reference.

Fix: treat an unmatched `]` or `}` like an unmatched `)`, and add Rust tests for both, next to `found_in_text_keeps_refs_at_real_word_starts`. Then move sase's core pin.

---

\## Bug

- **Location:** `sase-core:crates/sase_core/src/question_copy/detect.rs:trim_sentence_punctuation`

`detect_question_copy_candidates("See [plan:202611/example.md] now.", ())` returns `plan:202611/example.md]`. The `{…}` form returns `plan:202611/example.md}`. The `(…)` form is correct.


Copying such a value from a question or gate puts a reference on the clipboard that does not resolve.

## Lineage

```mermaid
flowchart TD
    n0["sase-25i: sase-core: copy detector keeps a closing ] or } on references [open]"]
```
