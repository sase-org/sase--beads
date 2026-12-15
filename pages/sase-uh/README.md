# Bead: sase-uh — Batched memory selector rendering drops Children section for flat parent paths

[Bead Pages](../README.md) / sase-uh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ud.2--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-ud.2.md) · **Size:** small
**Created:** 2026-08-26 15:27:03 EDT · **Closed:** 2026-08-27 09:43:05 EDT

## Description

While verifying sase-ud.2, just check-full failed tests/memory/test_memory_selector_render.py::test_note_section_retains_children_listing_beneath_its_header. Focused repro still fails on the current tree. The resolved batch discovers notes with canonical paths like sase/memory/parent.md, but child frontmatter stores parent: parent.md, so render_children_section does not match the child when memory_selector_batch_markdown renders a multi-note batch.

---

\## Bug

- **Location:** `src/sase/memory/render.py::memory_note_markdown / src/sase/memory/notes.py::render_children_section`

uv run pytest tests/memory/test_memory_selector_render.py::test_note_section_retains_children_listing_beneath_its_header -q

sase memory read/show multi-note output can omit the required ## Children section beneath a selected parent note, so agents may miss required reference-memory child notes.

## Notes

[2026-08-27T13:43:05Z · 0eq] Stale-bead sweep 2026-08-27 (project owner asked for a review of every open task bead in sase and bob-cli). Verified at master eaf4ea891 in workspace sase_15 after just install. .venv/bin/python -m pytest tests/memory/test_memory_selector_render.py::test_note_section_retains_children_listing_beneath_its_header -q -p no:randomly -> 1 passed in 2.27s (0.01s call). The batched-render Children mismatch this bead reproduced no longer occurs; 95dc60c5a ('feat(memory): add MEMORY FILE header to multi-note selector batch renders') is the most likely fix in that path.

## +1 Evidence

> **+1** by `sase-ug.3` · 2026-08-26 16:50:38 EDT
> **Observed since:** 2026-08-26 15:39:13 EDT
>
> Independent reproduction during unrelated sase-ug.3 (projected-artifact-link-edges) work on 2026-08-26 at HEAD 20aa9fd2c: just test-scoped failed tests/memory/test_memory_selector_render.py::test_note_section_retains_children_listing_beneath_its_header with ValueError: substring not found ('## Children'). Confirmed pre-existing via git stash on a clean tree -- same failure with zero artifact-link changes applied.

## Lineage

```mermaid
flowchart TD
    n0["sase-uh: Batched memory selector rendering drops Children section for flat parent paths [closed]"]
```
