# Bead: sase-hf — Xprompt memories and memory namespace invocation

[Bead Pages](../README.md) / sase-hf

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.vh.f3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.vh.f3/README.md) · **Assignee:** `sase-hf.land`
**Created:** 2026-08-08 08:49:43 EDT · **Closed:** 2026-08-11 06:17:28 EDT
**Plan:** [202608/xprompt\_memories.md](https://github.com/sase-org/sase--plans/blob/main/202608/xprompt_memories.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/xprompt_memories.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/xprompt_memories.md

<!-- sase:links:end -->

## Description

Valid SASE memory notes are exposed as an explicit xprompt-memory type under the required memory/ namespace, so the active context's glossary note expands with #memory/glossary while bare #glossary remains unresolved.

## Notes

[2026-08-08T13:58:06Z · sase-ha.land] DISCOVERED ISSUE: sase-hf.1's CONTENT_LAYOUT_SCHEMA_VERSION 2->3 bump is committed on sase-core master (cd52cb8, one commit past the v0.20.0 release 410498d) but this repo's Python test still pins the old value, so 'just check-full' now fails in every sase workspace. Reproduction (workspace sase_11, sase master 204537c97, clean tree, 2026-08-08): 'just check-full' -> all lint gates green, then '1 failed, 27601 passed, 10 skipped' with tests/test_content_layout.py::test_project_home_and_chezmoi_named_paths_are_canonical asserting 'layout.schema_version == 2' and getting 3. Cause is not local drift: Justfile's _core-overrides-arg deliberately writes .venv/sase-core-rs-overrides.txt and builds sase-core-rs from the linked sase-core checkout whenever Cargo.toml + cargo exist, so every workspace that ran 'just install' after cd52cb8 gets schema 3 while pyproject still pins sase-core-rs>=0.20.0,<0.21.0 (uv.lock resolves 0.20.0). The Python layout dataclass already carries the new memory/memory_readme LayoutPaths and all 27601 other tests pass, so only the exact-version assertion is stale. Fix belongs with sase-hf.2's Python adoption: release sase-core 0.21.0, raise the floor, and update tests/test_content_layout.py:25. Found by epic land agent sase-ha.land while running check-full over epic sase-ha's landing tree; unrelated to the Muse provider work.

[2026-08-11T10:17:28Z · xr] OWNER-DIRECTED CLOSE (audit of open epics with no open child phases, 2026-08-11). sase-hf.5 completed cross-runtime verification (cargo test --workspace, cargo clippy -D warnings, just install, just check-full, sase validate, sase memory init --check, and live CLI smoke confirming #memory/glossary expands while #glossary does not). Its land agent sase-hf.land demonstrably ran -- it recorded a DISCOVERED ISSUE on sase-hb the same day -- but never closed this bead. Disposition of open items: the CONTENT_LAYOUT_SCHEMA_VERSION drift reported here is resolved (tests/test_content_layout.py now asserts schema_version 5 against the released core floor); sase-hf.5's PROPOSED FOLLOW-UP about 5 misattributed published bead-page commit links no longer reproduces -- today's 'sase doctor' reports no such finding, and 'sase bead doctor' warns only about legacy design references and one unresolvable artifact ref, none of them commit-link attribution. Nothing in this epic's scope remains.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-hf.1](sase-hf.1.md) | Shared xprompt-memory layout and catalog contract | ✓ closed | medium | 2026-08-08 | 1 | 1 |
| [sase-hf.2](sase-hf.2.md) | Python discovery and expansion integration | ✓ closed | medium | 2026-08-08 | 1 | 1 |
| [sase-hf.3](sase-hf.3.md) | CLI, ACE, helper, and editor presentation | ✓ closed | medium | 2026-08-08 | 1 | 1 |
| [sase-hf.4](sase-hf.4.md) | Memory documentation and glossary regeneration | ✓ closed | small | 2026-08-08 | 1 | 1 |
| [sase-hf.5](sase-hf.5.md) | Cross-runtime verification | ✓ closed | small | 2026-08-08 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-hf: Xprompt memories and memory namespace invocation [closed]"]
    n1["sase-hf.1: Shared xprompt-memory layout and catalog contract [closed]"]
    n2["sase-hf.2: Python discovery and expansion integration [closed]"]
    n3["sase-hf.3: CLI, ACE, helper, and editor presentation [closed]"]
    n4["sase-hf.4: Memory documentation and glossary regeneration [closed]"]
    n5["sase-hf.5: Cross-runtime verification [closed]"]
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
| [bbugyi200.athena.sase-hf.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-hf.1/README.md) | [sase-hf.1](sase-hf.1.md) | 1 |
| [bbugyi200.athena.sase-hf.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-hf.2/README.md) | [sase-hf.2](sase-hf.2.md) | 1 |
| [bbugyi200.athena.sase-hf.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-hf.3/README.md) | [sase-hf.3](sase-hf.3.md) | 1 |
| [bbugyi200.athena.sase-hf.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-hf.4/README.md) | [sase-hf.4](sase-hf.4.md) | 1 |
| [bbugyi200.athena.sase-hf.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-hf.5/README.md) | [sase-hf.5](sase-hf.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@cd52cb8`](https://github.com/sase-org/sase-core/commit/cd52cb825e044795160dda8eef77e5e9c84800c1) | feat(xprompt): load memory notes as invokable memory xprompts | [sase-hf.1](sase-hf.1.md) | 2026-08-08 09:20:33 EDT |
| sase | [`1c45d48`](https://github.com/sase-org/sase/commit/1c45d483f83e0a0f96dfa1558b5d661e8becd25d) | feat(xprompt): load memory notes as xprompts | [sase-hf.2](sase-hf.2.md) | 2026-08-08 10:11:47 EDT |
| sase | [`5f0da4b`](https://github.com/sase-org/sase/commit/5f0da4b331d7b72587fa8090954899a11fb5acff) | docs(xprompt): document explicit #memory/\<stem\> inclusion and regenerate memory outputs | [sase-hf.4](sase-hf.4.md) | 2026-08-08 10:30:58 EDT |
| sase | [`7631dc2`](https://github.com/sase-org/sase/commit/7631dc218a3f69616968d44d885ae231c5a351cd) | feat: expose memory entries across xprompt surfaces | [sase-hf.3](sase-hf.3.md) | 2026-08-08 11:00:06 EDT |
| sase-core | [`sase-core@70b148b`](https://github.com/sase-org/sase-core/commit/70b148b6369ef4729e72eb5f66f2c43d4d4d54bf) | fix: drop stale dynamic memory diagnostics | [sase-hf.5](sase-hf.5.md) | 2026-08-08 11:23:37 EDT |
