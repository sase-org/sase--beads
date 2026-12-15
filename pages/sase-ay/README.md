# Bead: sase-ay — Bare \`@\` opens one reference menu for artifact kinds and local files

[Bead Pages](../README.md) / sase-ay

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-ay.land`
**Created:** 2026-07-29 18:22:57 EDT · **Closed:** 2026-07-29 20:47:40 EDT
**Plan:** [202607/at\_reference\_completion\_menu.md](https://github.com/sase-org/sase--plans/blob/main/202607/at_reference_completion_menu.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/at_reference_completion_menu.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/at_reference_completion_menu.md

<!-- sase:links:end -->

## Description

Typing `@` in the ACE prompt input or in an LSP-backed editor immediately opens a single reference menu whose artifact-kind rows and local file-path rows are visibly grouped, with menu policy shared by Rust core so both frontends agree, and with no filesystem work on the keystroke path.

## Notes

[2026-07-30T00:47:40Z · sase-ay.land] Landed epic sase-ay. Verified all 8 phases against source, not just notes: Rust core crates/sase_core/src/editor/at_reference.rs (bare-@ context, path-shaped tokens, pure grouped menu builder, 200-row group caps, leading-group shared extension), PyO3 at_reference_context/at_reference_menu bindings, and LSP at_reference_completion_response with sigil-inclusive filter_text plus 0:/1: group sort_text — all three shipped in sase-core v0.12.15 (93e6a69, e1d7ed4, dba90da). Python side verified: file_completion.completion_visible_rows/completion_scroll_offset derive the row budget from real panel capacity (8 content rows, minus 1 for the overflow line, minus 1 more for a group rule) so a 15-row menu keeps its highlight on screen; prompt_path_inventory.py provides mtime+inode-token snapshots loaded only on the prompt-path-inventory worker with warm-on-focus from prompt_input_bar and the stack renderer; artifact_ref_completion.py is now a mapping layer over the binding; Enter ownership falls through to submit only for an un-narrowed bare-@ menu; directory rows drill down and file rows insert the @ sigil; grouped rendering, the padded '-- files . <base-dir>' rule, adaptive Kind-stage titles, and the at_reference_completion_panel_120x40.png golden are all present; docs/ace.md, docs/configuration.md, docs/editor.md, and the help-modal '@ -> Artifact kinds + local files' entry are in sync. Exercised the facade directly: bare @ returns artifacts-then-files, @pl narrows both groups, @src/ returns files only with the directory preserved in the insertion, @.h reveals dotfiles, and @foo!/mail@example.com/word@ correctly yield no context. Integration with work that landed during the epic: fixed the version window the binding phase was supposed to bump -- pyproject.toml pinned sase-core-rs>=0.12.14 (bumped by non-epic sase-ax commit 30e2ed37e) while at_reference_context/at_reference_menu only exist in 0.12.15, so CI's published-core-minimum-smoke job (tools/check_sase_core_rs_bindings against the declared minimum) would have failed and a fresh PyPI install would have broken the @ menu at runtime; bumped to >=0.12.15, refreshed uv.lock, and updated the pin-tracking assertion in tests/test_sase_core_rs_telemetry_smoke_tool.py. Confirmed sase-ax's af4295179 (warm artifact completion through the Rust query facade) already integrates cleanly on top of the sase-ay.6 rewrite, that Ctrl+T dispatch puts the @ menu ahead of the path-like-token provider, that no legacy artifact-ref completion callers remain in this repo, and that sase-nvim needs no change because its default 'auto' backend prefers the LSP. Also added the epic plan's missing reciprocal PROMPT link (sase validate now reports only the two unrelated sase-b0/sase-az plan-link errors) and documented the group-rule row reservation in docs/ace.md. just lint is fully green including symvision (the sase-ay(PromptPathRow) epic-symbol whitelist entry was already retired in sase-ay.6); just test: 23,990 passed with two pre-existing parallel-only flakes (test_stall_watchdog, test_artifact_files_modal_copy) that both pass in isolation and touch no epic code.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-ay.1](sase-ay.1.md) | Shared \`@\` reference menu core | ✓ closed | medium | 2026-07-29 | 1 | 1 |
| [sase-ay.2](sase-ay.2.md) | PyO3 bindings for the reference menu | ✓ closed | small | 2026-07-29 | 1 | 1 |
| [sase-ay.3](sase-ay.3.md) | Editor LSP reference completion | ✓ closed | medium | 2026-07-29 | 1 | 1 |
| [sase-ay.4](sase-ay.4.md) | Completion panel row budget | ✓ closed | small | 2026-07-29 | 1 | 1 |
| [sase-ay.5](sase-ay.5.md) | Warm local path inventory for the prompt | ✓ closed | medium | 2026-07-29 | 1 | 1 |
| [sase-ay.6](sase-ay.6.md) | TUI reference menu behavior | ✓ closed | medium | 2026-07-29 | 1 | 1 |
| [sase-ay.7](sase-ay.7.md) | Grouped menu rendering | ✓ closed | medium | 2026-07-29 | 1 | 1 |
| [sase-ay.8](sase-ay.8.md) | Documentation and help sync | ✓ closed | small | 2026-07-29 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-ay: Bare `@` opens one reference menu for artifact kinds and local files [closed]"]
    n1["sase-ay.1: Shared `@` reference menu core [closed]"]
    n2["sase-ay.2: PyO3 bindings for the reference menu [closed]"]
    n3["sase-ay.3: Editor LSP reference completion [closed]"]
    n4["sase-ay.4: Completion panel row budget [closed]"]
    n5["sase-ay.5: Warm local path inventory for the prompt [closed]"]
    n6["sase-ay.6: TUI reference menu behavior [closed]"]
    n7["sase-ay.7: Grouped menu rendering [closed]"]
    n8["sase-ay.8: Documentation and help sync [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n6
    n3 -.-> n8
    n4 -.-> n7
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ay.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ay.1/README.md) | [sase-ay.1](sase-ay.1.md) | 1 |
| [bbugyi200.athena.sase-ay.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ay.2/README.md) | [sase-ay.2](sase-ay.2.md) | 1 |
| [bbugyi200.athena.sase-ay.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ay.3/README.md) | [sase-ay.3](sase-ay.3.md) | 1 |
| [bbugyi200.athena.sase-ay.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ay.4/README.md) | [sase-ay.4](sase-ay.4.md) | 1 |
| [bbugyi200.athena.sase-ay.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ay.5/README.md) | [sase-ay.5](sase-ay.5.md) | 1 |
| [bbugyi200.athena.sase-ay.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ay.6/README.md) | [sase-ay.6](sase-ay.6.md) | 1 |
| [bbugyi200.athena.sase-ay.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ay.7/README.md) | [sase-ay.7](sase-ay.7.md) | 1 |
| [bbugyi200.athena.sase-ay.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ay.8/README.md) | [sase-ay.8](sase-ay.8.md) | 1 |
| [bbugyi200.athena.sase-ay.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ay.land/README.md) | [sase-ay](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`53b3496`](https://github.com/sase-org/sase/commit/53b34965f1cf960e92935ca1ec999ff9c24ec4f7) | fix(ace): keep completion panel rows within budget | [sase-ay.4](sase-ay.4.md) | 2026-07-29 18:49:21 EDT |
| sase | [`dc3462d`](https://github.com/sase-org/sase/commit/dc3462d484a7cccabe4173a9182cf12779f2afdd) | perf(tui): warm prompt path inventory off keystrokes | [sase-ay.5](sase-ay.5.md) | 2026-07-29 18:56:09 EDT |
| sase-core | [`sase-core@93e6a69`](https://github.com/sase-org/sase-core/commit/93e6a69f8771a0dcf24664b20cbb173213bf6280) | feat(editor): add shared at-reference menu core | [sase-ay.1](sase-ay.1.md) | 2026-07-29 18:56:13 EDT |
| sase-core | [`sase-core@e1d7ed4`](https://github.com/sase-org/sase-core/commit/e1d7ed481ffcbcf71055fd23f58d349b7813b15e) | feat(lsp): add unified at-reference completion | [sase-ay.3](sase-ay.3.md) | 2026-07-29 19:11:14 EDT |
| sase-core | [`sase-core@dba90da`](https://github.com/sase-org/sase-core/commit/dba90da3b781bc5cd4c59a82d5fc47ceb24f33a2) | feat(py): expose at-reference menu bindings | [sase-ay.2](sase-ay.2.md) | 2026-07-29 19:14:29 EDT |
| sase | [`9eb1f5d`](https://github.com/sase-org/sase/commit/9eb1f5d29e4182d3a41049ec67e80ca2907b7d93) | feat(tui): unify @ reference completion menu | [sase-ay.6](sase-ay.6.md) | 2026-07-29 19:43:13 EDT |
| sase | [`fedea3a`](https://github.com/sase-org/sase/commit/fedea3aa9b28d063add5edc2e83fbe108d0bae19) | feat(tui): render grouped @ reference completions | [sase-ay.7](sase-ay.7.md) | 2026-07-29 20:06:55 EDT |
| sase | [`9d8a700`](https://github.com/sase-org/sase/commit/9d8a70048e5aabeb5c594d1d50e28ba7f36fb84e) | docs: document grouped at-reference completion | [sase-ay.8](sase-ay.8.md) | 2026-07-29 20:27:14 EDT |
| sase | [`e9b17a8`](https://github.com/sase-org/sase/commit/e9b17a884aa1b0207d61a5f434541dbe6738a34b) | build(deps): require sase-core-rs\>=0.12.15 for the \`@\` reference menu | [sase-ay](README.md) | 2026-07-29 20:52:30 EDT |
| sase--plans | [`sase--plans@16d740d`](https://github.com/sase-org/sase--plans/commit/16d740dee829d2bbfa8f36f8a0d31b123e5499ba) | docs(plans): close out the \`@\` reference menu plan | [sase-ay](README.md) | 2026-07-29 20:53:09 EDT |
