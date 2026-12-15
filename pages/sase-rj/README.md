# Bead: sase-rj — Complete xprompt directive completion in ACE and external editors

[Bead Pages](../README.md) / sase-rj

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.08s](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.08s.md) · **Assignee:** `sase-rj.land`
**Created:** 2026-08-20 13:44:18 EDT
**Plan:** [202608/xprompt\_directive\_completion\_parity.md](https://github.com/sase-org/sase--plans/blob/main/202608/xprompt_directive_completion_parity.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/xprompt_directive_completion_parity.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-ss][2] | The colon-arg completion abort lives in the directive/xprompt completion surface that epic sase-rj owns |
| related | [bead:sase-vj][3] | The mismatch lives in the directive completion surface that epic sase-rj owns, but the runtime-parser product choice is separate from the replacement-range fix |
| related | [bead:sase-vl][4] | sase-rj owns the ACE/LSP directive-completion contract and this wait-prose parity test |
| related | [bead:sase-y9][5] | sase-rj owns the ACE/LSP directive-completion contract these parity nodes assert |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/xprompt_directive_completion_parity.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ss/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vj/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vl/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-y9/README.md

<!-- sase:links:end -->

## Description

Give every supported xprompt directive, syntax form, keyword name, and useful keyword value one shared, responsive completion contract across the prompt input widget and the xprompt LSP.

## Notes

[2026-08-21T09:52:43Z · sase-rj.land] DISCOVERED ISSUE: The approved raise_directive_core_floor tale is blocked because the required published floor does not exist yet. On 2026-08-21, after 'sase repo open sase-core' fast-forwarded the linked checkout, /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_16/sase/repos/linked/sase-core/Cargo.toml still declares version 0.29.5, while the directive_contract, directive_completion_context, and directive_completion_candidates bindings are present in source and changelog. PyPI JSON for https://pypi.org/pypi/sase-core-rs/json reports latest_info 0.29.5, releases ending at 0.29.5, and has_0.29.6 false. Reproduction in the sase workspace: raising pyproject.toml to 'sase-core-rs>=0.29.6,<0.30.0' then running 'uv lock --upgrade-package sase-core-rs' fails with 'Because only sase-core-rs<=0.29.5 is available ... requirements are unsatisfiable'; 'just install' also fails because the linked core checkout version 0.29.5 is behind the edited floor. Publish/bump the core release first, then rerun the tale.

[2026-08-21T19:24:24Z · 09u.f0] DISCOVERED ISSUE: During compact_bead_wait_status_tokens verification on 2026-08-21 after just install, just check escalated to the full scoped lane and every tests/test_xprompt_directive_completion_parity.py node failed because the expected .venv/bin/sase-xprompt-lsp binary is missing. Focused rerun reproduced the missing-binary failure directly via LspSession. The local diff only changes ACE wait-status presentation/docs/tests and one PNG golden, so this belongs to the active xprompt directive completion/LSP parity epic rather than the wait-token work.

[2026-08-21T20:42:08Z · 0a2.f1] DISCOVERED ISSUE: During Statistics description-rail verification on 2026-08-21 after just install, just check escalated to the full suite and every tests/test_xprompt_directive_completion_parity.py node failed because .venv/bin/sase-xprompt-lsp is missing. This matches the earlier missing-binary report on this epic. The Statistics presentation diff does not own the xprompt LSP install path.

[2026-08-21T23:16:10Z · sase-rr.5.land] DISCOVERED ISSUE corroboration from phases sase-rr.5.3 and sase-rr.5.4: escalated full-suite runs after plain just install could not execute tests/test_xprompt_directive_completion_parity.py because .venv/bin/sase-xprompt-lsp was absent; phase sase-rr.5.5 later ran the LSP parity suite successfully after the workspace had the binary. This supports the existing install-path issue on this epic; no standalone task created.

[2026-08-22T01:44:44Z · toobig-3d.split_file.src.sase.finalizers.declaration.0] DISCOVERED ISSUE: Independent missing-LSP reproduction during declaration.py module-split verification at HEAD 2ce7483f2581011148f3d9717a492e55dcec2a31 after the required plain just install. just check's full-suite escalation failed tests/test_xprompt_directive_completion_parity.py because .venv/bin/sase-xprompt-lsp was absent; a focused serial rerun failed directly in LspSession for the same missing binary. This corroborates the existing fresh-workspace install-path reports on this active xprompt completion epic; no standalone task created.

[2026-08-22T20:34:42Z · 0bc--1] DISCOVERED ISSUE: sase-s5 landing just check-full (monitor pzxzwq76e9gb, HEAD 50534e4f8) passed the full pytest cost lane, then the flake-baseline gate named tests/ace/tui/widgets/test_directive_completion_candidates.py::test_id_parenthesized_completion_advertises_identity_keywords (2 eligible hits in sase_17 on 2026-08-20, one clean-tree) and tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_directive_name_rows_match (2 dirty-tree hits). Live nodes passed in this cost lane. identity_keywords is ACE %id() keyword-name completion (bead=/clan=/family=/tribe=), in this epic's shared directive keyword-name contract; the parity node matches the existing missing-.venv/bin/sase-xprompt-lsp reports here. File-hook producer-filter work does not own directive completion. No standalone task created.

[2026-08-28T14:59:25Z · sase-v2.land] DISCOVERED ISSUE: root cause for the missing .venv/bin/sase-xprompt-lsp reports on this epic (notes #2, #3, #4, #5, #6). Justfile's `rust-lsp-install` recipe builds with a bare `cargo build --release -p sase_xprompt_lsp` that does NOT pin CARGO_TARGET_DIR, so on any host whose ~/.cargo/config.toml sets `[build] target-dir` the binary lands there instead of under the checkout. The recipe then copies from the hard-coded `{{ sase_core_dir }}/target/release/sase-xprompt-lsp`, which never exists on such a host. Because that recipe body chains with ';' rather than '&&', the failed cp does not stop the recipe: it still prints '[rust-lsp-install] installed <dest>' and exits 0, so `just install` reports success while .venv/bin/sase-xprompt-lsp keeps whatever stale copy was there.

REPRODUCED 2026-08-28 in workspace sase_26 while landing epic sase-v2. `just install` printed:
  cp: cannot stat '<ws>/sase/repos/linked/sase-core/target/release/sase-xprompt-lsp': No such file or directory
  chmod: cannot access '<venv>/bin/sase-xprompt-lsp.tmp.2820361': No such file or directory
  mv: cannot stat '<venv>/bin/sase-xprompt-lsp.tmp.2820361': No such file or directory
  [rust-lsp-install] installed <venv>/bin/sase-xprompt-lsp
and still exited 0. Evidence: ~/.cargo/config.toml has `[build] target-dir = "/mnt/poseidon/cargo-target"`; `<ws>/sase/repos/linked/sase-core/target` does not exist; the freshly built binary is at /mnt/poseidon/cargo-target/release/sase-xprompt-lsp (mtime 2026-08-28 10:51, this run); .venv/bin/sase-xprompt-lsp was left at its stale 2026-08-26 08:27 copy. A fresh workspace with no prior copy is exactly the missing-binary case reported in notes #2-#6.

CONTRAST: the sibling `rust-dev-install` recipe does not have this bug — it exports CARGO_TARGET_DIR="$sase_core_abs/target/uv-tool-lsp" before building, so its cp source is correct by construction.

SUGGESTED FIX: pin CARGO_TARGET_DIR in `rust-lsp-install` the way `rust-dev-install` does (or resolve the real path with `cargo metadata --format-version 1`), and chain the cp/chmod/mv with '&&' so a failed install cannot report success. Not caused by epic sase-v2; routed here because this epic already owns the xprompt LSP install-path issue. No standalone task created.

[2026-09-07T21:50:24Z · sase-xz.land--2] DISCOVERED ISSUE: two nodes in the ACE/LSP directive-completion parity file this epic owns, tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_include_dispatch_directive_when_enabled and ::test_ace_and_lsp_include_dispatch_machine_rows_when_enabled, were promoted over the reproducible-flake baseline by just check-full monitor 4fvbspmpxjw5 during the sase-xz landing and are now baselined under ready flake task sase-y9. They co-fail in all three promoting records and pass in isolation; leading hypothesis is a stale sase_core_rs/sase-xprompt-lsp install missing the %dispatch vocabulary (see sase-v6). This is the third node in this file to need a baseline entry, after sase-vl's wait-prose node.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-rj.1](sase-rj.1.md) | Canonical directive completion contract in sase-core | ✓ closed | medium | 2026-08-20 | 1 | 1 |
| [sase-rj.2](sase-rj.2.md) | Complete contextual directive support in the xprompt LSP | ✓ closed | medium | 2026-08-20 | 1 | 2 |
| [sase-rj.3](sase-rj.3.md) | Complete responsive directive support in the ACE prompt widget | ✓ closed | medium | 2026-08-20 | 1 | 1 |
| [sase-rj.4](sase-rj.4.md) | Lock runtime, widget, and LSP parity with tests and documentation | ✓ closed | medium | 2026-08-20 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-rj: Complete xprompt directive completion in ACE and external editors [in_progress]"]
    n1["sase-rj.1: Canonical directive completion contract in sase-core [closed]"]
    n2["sase-rj.2: Complete contextual directive support in the xprompt LSP [closed]"]
    n3["sase-rj.3: Complete responsive directive support in the ACE prompt widget [closed]"]
    n4["sase-rj.4: Lock runtime, widget, and LSP parity with tests and documentation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-rj.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-rj.1/README.md) | [sase-rj.1](sase-rj.1.md) | 1 |
| [bbugyi200.athena.sase-rj.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-rj.2/README.md) | [sase-rj.2](sase-rj.2.md) | 2 |
| [bbugyi200.athena.sase-rj.3](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-rj.3.md) | [sase-rj.3](sase-rj.3.md) | 1 |
| [bbugyi200.athena.sase-rj.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-rj.4/README.md) | [sase-rj.4](sase-rj.4.md) | 1 |
| [bbugyi200.athena.sase-rj.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-rj.land.md) | [sase-rj](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@04c27f2`](https://github.com/sase-org/sase-core/commit/04c27f2a22a9d1e621b6acec666789a3fb89395e) | feat(editor): add canonical xprompt directive completion contract | [sase-rj.1](sase-rj.1.md) | 2026-08-20 14:20:14 EDT |
| sase-core | [`sase-core@16b1594`](https://github.com/sase-org/sase-core/commit/16b15944e4fb5fd73c8a8e22d25d2fc6944708a6) | feat(editor): drive xprompt LSP directive completion from the shared contract | [sase-rj.2](sase-rj.2.md) | 2026-08-20 15:18:20 EDT |
| sase | [`eadc738`](https://github.com/sase-org/sase/commit/eadc7389ccee0b7ab73cb803bf6644216ecdaa57) | feat(editor): include bounded bead rows in helper-bridge agent-catalog | [sase-rj.2](sase-rj.2.md) | 2026-08-20 15:22:36 EDT |
| sase | [`1830524`](https://github.com/sase-org/sase/commit/1830524b09be6ce7c5e62ca007d400e8655734b7) | feat(ace): complete prompt-widget xprompt directive completion | [sase-rj.3](sase-rj.3.md) | 2026-08-20 15:52:16 EDT |
| sase | [`0e80b9f`](https://github.com/sase-org/sase/commit/0e80b9f96a6b4c599be747818e39894ff4319ef5) | fix(ace): omit model alias self references from completion | [sase-rj.4](sase-rj.4.md) | 2026-08-21 05:39:34 EDT |
