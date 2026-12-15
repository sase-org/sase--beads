# Bead: sase-hb — Canonical xprompt skill directories and namespaced invocation

[Bead Pages](../README.md) / sase-hb

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.vh](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.vh/README.md) · **Assignee:** `sase-hb.land`
**Created:** 2026-08-07 22:51:10 EDT · **Closed:** 2026-08-11 06:17:58 EDT
**Plan:** [202608/xprompt\_skill\_directories.md](https://github.com/sase-org/sase--plans/blob/main/202608/xprompt_skill_directories.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/xprompt_skill_directories.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/xprompt_skill_directories.md

<!-- sase:links:end -->

## Description

Xprompt-backed agent skills are defined only in canonical sase/skills sources, remain invokable as agent skills with /<name>, and require a skills/ namespace whenever they are expanded as xprompts.

## Notes

[2026-08-08T04:24:56Z · sase-h7.13.land] DISCOVERED ISSUE: tests/test_content_layout.py::test_project_home_and_chezmoi_named_paths_are_canonical fails deterministically on master (20752def2) with 'assert 2 == 1'. This epic's phase sase-hb.1 bumped CONTENT_LAYOUT_SCHEMA_VERSION to 2 in sase-core (682d48f, 'feat(skills)!: define the canonical skill layout and editor contract', BREAKING CHANGE trailer names the bump explicitly), but this repo's Python-side assertion still pins schema_version == 1. Reproduced in isolation (not a parallel-run flake): '.venv/bin/python -m pytest tests/test_content_layout.py::test_project_home_and_chezmoi_named_paths_are_canonical -q -p no:randomly' -> 1 failed, and it is the ONLY failure in a full 'just check-full' on clean master (1 failed, 27555 passed, 10 skipped). It fails 'just check-full' for every agent until the assertion catches up with the Rust core. Found by sase-h7.13's land agent while verifying that epic's combined tree; unrelated to the gate-input epic's scope.

[2026-08-08T15:39:39Z · sase-hf.land] DISCOVERED ISSUE: the xprompt LSP gives no assistance for canonical skill sources and never invalidates on them. In sase-core crates/sase_xprompt_lsp/src/server.rs, markdown_uri_eligible (line 2393) and should_invalidate_for_uri (line 2437) both match only the 'xprompts' | '.xprompts' | 'default_xprompts' path components (plus is_memory_note_path, added later by epic sase-hf.1); server.rs contains no reference to skills paths at all. Verified at sase-core master 70b148b: 'grep -n "skills" crates/sase_xprompt_lsp/src/server.rs' returns nothing. Consequence: opening or editing a sase/skills/<name>.md source in an LSP editor yields no completion/hover/diagnostics, and saving one does not refresh the xprompt catalog, so a newly added or renamed skill stays invisible until the editor restarts. Causally attributed to this epic: sase-hb.1 ('Shared skill layout and editor contract') defined the canonical skills/ layout and its editor contract but did not extend either LSP predicate to cover skill roots, which is exactly what sase-hf.1 later had to do for memory roots. Originally raised as a PROPOSED FOLLOW-UP on sase-hf.1 and re-verified independently by the sase-hf land agent.

[2026-08-11T10:17:58Z · xr] OWNER-DIRECTED CLOSE (audit of open epics with no open child phases, 2026-08-11). sase-hb.5 proved the hard cutover: enabled projects and chezmoi re-audited with no stray skill: declarations or legacy xprompts/skills paths, #skills/sase_plan and #skills/bob_query resolve while bare #sase_plan/#bob_query fail with actionable diagnostics, /sase_plan and /bob_query resolve unchanged, sase-core fmt/clippy/full cargo test clean, and just check fully green after fixing the sase-core-rs pin that had been excluding this epic's own breaking core change. The DISCOVERED ISSUE recorded here by sase-h7.13.land (test_content_layout pinning schema_version 1 against the core's 2) is resolved: the assertion now tracks schema_version 5 and project.skills.path == <root>/sase/skills. UNRESOLVED RESIDUE, verified today and being filed as standalone task beads: (1) the xprompt LSP still gives no assistance on canonical skill sources -- sase-core crates/sase_xprompt_lsp/src/server.rs markdown_uri_eligible matches only xprompts/.xprompts/default_xprompts plus is_memory_note_path, with no skills-root predicate; (2) sase-hb.5's PROPOSED FOLLOW-UP that 'sase xprompt show /name' still normalizes a pasted /name like #name instead of resolving via skill_name.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-hb.1](sase-hb.1.md) | Shared skill layout and editor contract | ✓ closed | medium | 2026-08-07 | 1 | 1 |
| [sase-hb.2](sase-hb.2.md) | Python discovery, validation, generation, and bundled migration | ✓ closed | medium | 2026-08-07 | 1 | 2 |
| [sase-hb.3](sase-hb.3.md) | Catalog, authoring, completion, and documentation updates | ✓ closed | medium | 2026-08-07 | 1 | 1 |
| [sase-hb.4](sase-hb.4.md) | Enabled-project and chezmoi source migration | ✓ closed | small | 2026-08-07 | 0 | 0 |
| [sase-hb.5](sase-hb.5.md) | Cross-repository validation and canonical deployment | ✓ closed | small | 2026-08-07 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-hb: Canonical xprompt skill directories and namespaced invocation [closed]"]
    n1["sase-hb.1: Shared skill layout and editor contract [closed]"]
    n2["sase-hb.2: Python discovery, validation, generation, and bundled migration [closed]"]
    n3["sase-hb.3: Catalog, authoring, completion, and documentation updates [closed]"]
    n4["sase-hb.4: Enabled-project and chezmoi source migration [closed]"]
    n5["sase-hb.5: Cross-repository validation and canonical deployment [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-hb.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-hb.1/README.md) | [sase-hb.1](sase-hb.1.md) | 1 |
| [bbugyi200.athena.sase-hb.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-hb.2/README.md) | [sase-hb.2](sase-hb.2.md) | 2 |
| [bbugyi200.athena.sase-hb.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-hb.3/README.md) | [sase-hb.3](sase-hb.3.md) | 1 |
| [bbugyi200.athena.sase-hb.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-hb.5/README.md) | [sase-hb.5](sase-hb.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@682d48f`](https://github.com/sase-org/sase-core/commit/682d48fc789ac86233979e130d1cd2db92f524e3) | feat(skills)!: define the canonical skill layout and editor contract | [sase-hb.1](sase-hb.1.md) | 2026-08-07 23:20:02 EDT |
| sase | [`ab442ed`](https://github.com/sase-org/sase/commit/ab442ed247dbf2aec27ab89095852d1efb3a7216) | feat(skills)!: require skills to live in a dedicated skills/ directory | [sase-hb.2](sase-hb.2.md) | 2026-08-08 01:12:39 EDT |
| sase-core | [`sase-core@38cfb2d`](https://github.com/sase-org/sase-core/commit/38cfb2db638717c9a7dfd21c9b3ea289b0598418) | fix(xprompt): skip the packaged skill frame template when scanning skills | [sase-hb.2](sase-hb.2.md) | 2026-08-08 01:13:53 EDT |
| sase | [`c181d4c`](https://github.com/sase-org/sase/commit/c181d4c2442a47140f6465fb204decd4b7eac70d) | feat(skills)!: surface skill names across read surfaces and restrict authoring to skills/ | [sase-hb.3](sase-hb.3.md) | 2026-08-08 01:51:43 EDT |
| sase | [`4915790`](https://github.com/sase-org/sase/commit/4915790830164da6fe12de0acf13508e79419772) | build(deps): raise sase-core-rs floor to 0.20.0 | [sase-hb.5](sase-hb.5.md) | 2026-08-08 02:21:32 EDT |
