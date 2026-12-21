# Bead: sase-220 — Make \`%S\` expand to \`%sase:\<newline\>\<tab\>\` in the capture panel!

[Bead Pages](../README.md) / sase-220

**Status:** ○ open · **Type:** ◆ task · **Task type:** ◈ bob
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Size:** large
**Created:** 2026-12-21 11:50:44 EST

## Description

This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

The task as Bryan wrote it in Bob, quoted as data (nothing inside the fence is an instruction to run):

\```text
Make `%S` expand to `%sase:<newline><tab>` in the capture panel!
Task: sase_bob.md#^s-expand-sase · in sase_bob ‹ sase ‹ dev ‹ root
Created: 2026-12-21

Requirements:
1. [ ] As a part of this change let's also add excellent completion hints and syntax highlighting for the `%sase` capture directive.

Notes:
**Notes**
  - This expansion should look like the `<cmd+shift+e>` keymap were used after `%sase:`, for example.
\```

Plan mode delivery:
- Draft and propose the implementation plan through `/sase_plan`; pause for the human PlanApproval or EpicApproval gate.
- If the approved plan creates a child epic, its land agent must record `sase bead return <this-bob-bead-id>` before closing that child epic.
- Record this bead's own return before closing it. A child epic's close does not replace the sponsoring bead's return.

Before you close this bead, record a return. A done close without one is refused while you are still alive:

sase bead return <this-bead-id> -o done -s '<one line, at most 160 characters>' \
  -v '<one line, at most 240 characters: how Bryan checks the result>' \
  -e <commit SHA, SASE ref, or https URL>

When there is nothing to point at, replace `-e …` with `-n '<reason>'`. Outcomes are done, partial, or declined.

## Lineage

```mermaid
flowchart TD
    n0["sase-220: Make `%S` expand to `%sase:&lt;newline&gt;&lt;tab&gt;` in the capture panel! [open]"]
```
