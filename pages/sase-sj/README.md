# Bead: sase-sj — Skill tests still require deleted sase\_hg\_commit source

[Bead Pages](../README.md) / sase-sj

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0c0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0c0.md) · **Size:** small
**Created:** 2026-08-23 16:15:20 EDT · **Closed:** 2026-08-24 00:21:15 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-pf][1] | sase-pf is earlier docs/xprompt.md bundled-skills table drift; this CI bead is leftover sase_hg_commit rows after the skill source was deleted |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pf/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/main/test_init_skills_sources.py::test_docs_xprompt_bundled_skills_table_matches_packaged_sources`

HEAD `6e99c7fc6` (`chore: Remove /sase_hg_commit`) deleted `src/sase/xprompts/skills/sase_hg_commit.md` but left the packaged-skill tests and the bundled-skills table in `docs/xprompt.md` still enumerating it. This is leftover from that removal, not from monitor-starter runtime work.

Same-tree rerun is identically red (2 failed in 1.53s). The table assertion diffs `sase_hg_commit` at index 6; the content tests raise `FileNotFoundError` for the deleted source.

Sister nodes from the same gap:

- `tests/main/test_init_skills_source_content.py::test_commit_skill_sources_do_not_reference_legacy_bead_flag[sase_hg_commit]`
- `tests/main/test_init_skills_source_content.py::test_commit_skill_sources_reject_legacy_sase_commit_cli[sase_hg_commit]`
- `tests/main/test_init_skills_source_content.py::test_hg_commit_skill_invokes_stitch_create`

Scope: drop `sase_hg_commit` from the docs table and from the skill-source tests. Related but not a duplicate: ready task `sase-pf` is earlier table drift (omitted rows), not this deleted-source leftover.

---

\## CI failure

- **Node:** `tests/main/test_init_skills_sources.py::test_docs_xprompt_bundled_skills_table_matches_packaged_sources`

HEAD 6e99c7fc6 deleted src/sase/xprompts/skills/sase_hg_commit.md; the tests read that path and the docs table still lists it. Same-tree pytest rerun is identically FileNotFoundError / table-diff red, so this is a standing source-tree mismatch, not intermittency.

## Notes

[2026-08-24T04:21:15Z · 0c3] Fixed stale /sase_hg_commit references by removing the deleted skill from docs/xprompt.md and generated-skill source tests, while keeping /sase_git_commit coverage. Verification: just test tests/main/test_init_skills_source_content.py tests/main/test_init_skills_sources.py::test_docs_xprompt_bundled_skills_table_matches_packaged_sources tests/main/test_parser_narrowing.py tests/test_agy_integration_polish.py::test_core_skills_generated_for_agy_under_antigravity_subpath tests/test_gemini_active_surface_guard.py => 41 passed on 2026-08-24.

## +1 Evidence

> **+1** by `toobig-3m.split_file.src.sase.ace.tui.widgets._agent_list_render_agent.0` · 2026-08-23 16:34:59 EDT
> **Observed since:** 2026-08-23 16:06:23 EDT
>
> Independent reproduction on 2026-08-23 while splitting _agent_list_render_agent.py. just check's scoped lane escalated (core-identity-changed from just install rebuilding sase_core_rs) and failed the same leftover sase_hg_commit nodes: test_docs_xprompt_bundled_skills_table_matches_packaged_sources (table still lists sase_hg_commit at index 6) plus the three test_init_skills_source_content.py FileNotFoundError params for the deleted skill source. Working tree only touches agent-list row render modules; this is the same deleted-source leftover, not render work.

> **+1** by `0c4` · 2026-08-23 21:51:33 EDT
> **Observed since:** 2026-08-23 21:31:20 EDT
>
> Independent reproduction on 2026-08-23 while recovering the finalizer declaration-channel test split. Targeted recovered tests passed (20 passed), but just check escalated to the governed full test lane and failed the existing deleted-source skill nodes: tests/main/test_init_skills_sources.py::test_docs_xprompt_bundled_skills_table_matches_packaged_sources plus the three tests/main/test_init_skills_source_content.py sase_hg_commit FileNotFoundError cases. A direct rerun of those four nodes was identically red (4 failed, 2 passed), while this workspace diff only touches tests/test_finalizer_declaration_channel*.py and tests/finalizer_declaration_channel_test_helpers.py.

## Lineage

```mermaid
flowchart TD
    n0["sase-sj: Skill tests still require deleted sase_hg_commit source [closed]"]
```
