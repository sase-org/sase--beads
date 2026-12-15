# Bead: sase-1ly — test\_project\_labels\_never\_derive\_from\_paths fails: repair\_archived\_prompt\_path derives Path(project\_file).parent.name

[Bead Pages](../README.md) / sase-1ly

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lj.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lj.land.md) · **Size:** small
**Created:** 2026-10-16 20:17:56 EDT · **Closed:** 2026-10-16 23:04:50 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1k4][1] | Adjacent project-labels-never-keys defect: project_display_label prefers a project_file-derived key; keep the presentation audit green when fixing either |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1k4/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1lj.2 (note #3) and corroborated by sase-1lj.3 (note #4) while working
epic sase-1lj; triaged and filed by the sase-1lj land agent.

`tests/test_project_display_presentation_audit.py::test_project_labels_never_derive_from_paths`
fails deterministically on master f6ff20ef2a (reproduced in isolation by the land agent):

\```
AssertionError: src/sase/ace/tui/actions/hints/_view_target_repair.py:repair_archived_prompt_path derives Path(project_file).parent.name
\```

Root cause: a9701c36e6 ("feat(ace): resolve logical plan hint targets", plan
`202610/v_hint_logical_plan_targets.md`, no bead) added
`repair_archived_prompt_path`, which computes
`project_key = Path(project_file).parent.name` to locate the project's agents sidecar
clone (`hidden_sidecar_clone_dir(project_key, AGENTS_SIDECAR_ROLE)`). That is an
identity use, not a display label, but the audit
(`tests/_project_display_presentation_audit_path_labels.py`) flags every
`project_file`-derived path expression under `src/sase/ace/tui/` that is not in
`_PATH_LABEL_EXEMPTIONS`.

Fix: route the key through the canonical project-key helper the other identity sites use
(for example `project_file_parent_name`) if one exists, or add a reviewed
`_PATH_LABEL_EXEMPTIONS` entry for this identity site, per decision
`project-labels-never-keys`. Do not weaken the audit.

---

\## CI failure

- **Node:** `tests/test_project_display_presentation_audit.py::test_project_labels_never_derive_from_paths`

Deterministic AST audit over source files: fails in isolation on every run on master f6ff20ef2a and on the clean base trees sase-1lj.2 and sase-1lj.3 stashed back to; introduced by a9701c36e6.

## Notes

[2026-10-17T01:49:17Z · sase-1le.20.1.land] Semantic duplicate of sase-1lx: same node (test_project_labels_never_derive_from_paths) and the same repair_archived_prompt_path root cause. Noted by the sase-1le.20.1 land agent during follow-up triage.

[2026-10-17T03:04:50Z · sase-1lh.7.5.land] Same resolved defect as sase-1lx. Commit f564f0f996 adds the storage-identity exemption for repair_archived_prompt_path without weakening display-label checks. Full project presentation audit passes in the 118-test landing set at 4cb33feae9.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ly: test_project_labels_never_derive_from_paths fails: repair_archived_prompt_path derives Path(project_file).parent.name [closed]"]
```
