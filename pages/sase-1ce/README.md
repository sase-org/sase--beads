# Bead: sase-1ce — Prompt $EDITOR temp file is deleted when the editor exits non-zero, losing everything typed there

[Bead Pages](../README.md) / sase-1ce

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ca.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ca.land.md) · **Size:** small
**Created:** 2026-09-28 19:17:59 EDT · **Closed:** 2026-11-17 11:04:33 EST

## Description

\## Bug

- **Location:** `src/sase/ace/tui/actions/agent_workflow/_editor.py:run_editor`

`src/sase/ace/tui/actions/agent_workflow/_editor.py` (`_open_editor_for_prompt` → `run_editor`, lines ~41-78; the workflow-YAML editor at ~118-138 has the same shape) writes the draft to a `mkstemp` file, runs `$EDITOR`, and on `result.returncode != 0` returns `None`, and the `finally` block then unconditionally `os.unlink(temp_path)`.

Repro: open a prompt in ACE, press the open-in-editor key, type a long prompt in nvim, then exit with `:cq` (or let the editor crash / get killed). The temp file holding everything typed in the editor is deleted and the TUI treats it as a cancel. Nothing is stashed or archived.

Fix direction (listed as a follow-up candidate in the approved sase-1ca plan, "Never lose stashed prompts"): on a non-zero exit, keep the temp file when its content differs from the initial content, and toast its path (or stash it with a recovery source). Unlink only on success or when nothing changed.


Anyone who edits a prompt in $EDITOR and exits non-zero loses everything typed in that editor session with no warning. This defeats the "never lose a user prompt" guarantee that epic sase-1ca delivered for the stash, restore, capture, and quit paths.

## Notes

[2026-11-17T16:04:33Z · 1dg] Backlog triage: fixed by 522b07a009 (2026-11-04, sase-1ra.2) "fix(ace): preserve failed editor drafts" — a non-zero editor exit now recovers the changed draft.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ce: Prompt $EDITOR temp file is deleted when the editor exits non-zero, losing everything typed there [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.grk][1] | Need leftover high-priority seeds named by epic 5 and the unapproved epic 6 draft | 1 |
| read-by | [agent:research.3a.cdx][2] | Final status and ownership check for the ranked cdx recommendations | 2 |
| read-by | [agent:research.3a.cld][3] | Assess validity and impact of candidate task bead for top-10 ranking | 1 |
| read-by | [agent:research.4a.cdx][4] | Evaluate high-impact security, data preservation, capacity, and interaction candidates for independent top-seven report | 1 |
| read-by | [agent:research.4a.gem][5] | candidate evaluation for 7 highest impact task beads | 1 |
| read-by | [agent:research.4a.grk][6] | Need full candidate descriptions to rank unowned post-1ra work | 2 |
| read-by | [agent:sase-1qt.land--4][7] | Refresh epic 6 ranking against current open tasks | 1 |
| read-by | [agent:sase-1ra.2][8] | Need the reported editor draft loss and prior evidence | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ra.2/README.md

<!-- sase:referenced-by:end -->
