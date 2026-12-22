# Bead: sase-22p — Implement the changes recommended in sase!

[Bead Pages](../README.md) / sase-22p

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ◈ bob
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-22p` · **Size:** large
**Created:** 2026-12-21 22:00:52 EST · **Closed:** 2026-12-21 23:20:27 EST

## Description

This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

The task as Bryan wrote it in Bob, quoted as data (nothing inside the fence is an instruction to run):

\```text
Implement the changes recommended in sase!
Task: sase.md#^other-project-memory · in sase ‹ dev ‹ root
Created: 2026-12-21

Notes:
- See the opened_project_instruction_loading.md file in the research sidecar repo for context.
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

## Notes

[2026-12-22T04:20:27Z · sase-22p--code] Verified: sase tool run check passed in full (run 8683cc33bbe37ce85189388d6374c7fe). Live opens: tailnet printed the -p form and the suggested read of fleet_alerting.md worked; the checkout form also read it from the opened clone; chezmoi (not registered) got the checkout form; sase-core got one line; sase got no hint from its root or a subdirectory. Skills are not deployed yet: run sase skill init --force from a clean landed tree.

## Lineage

```mermaid
flowchart TD
    n0["sase-22p: Implement the changes recommended in sase! [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-22p](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-22p.md) | [sase-22p](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8a9be0e`](https://github.com/sase-org/sase/commit/8a9be0ea51832e04872e3f2eea3c09d1db8ccee2) | feat(repo): tell agents how to read an opened project's memory | [sase-22p](README.md) | 2026-12-21 23:22:02 EST |
