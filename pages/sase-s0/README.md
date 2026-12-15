# Bead: sase-s0 — Beautiful and reliable final directive completion

[Bead Pages](../README.md) / sase-s0

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-rr.land.w1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-rr.land.w1.md) · **Assignee:** `sase-s0.land`
**Created:** 2026-08-21 16:34:58 EDT
**Plan:** [202608/final\_directive\_completion.md](https://github.com/sase-org/sase--plans/blob/main/202608/final_directive_completion.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/final_directive_completion.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/final_directive_completion.md

<!-- sase:links:end -->

## Description

The %final directive is easy to discover and safely completes configured finalizer selectors in ACE and external LSP editors, with shared semantics, responsive catalogs, clear policy metadata, and polished presentation.

## Notes

[2026-08-21T23:31:46Z · sase-s0.land--3] VERIFIED: tale plan:202608/final_directive_parity_completion.md is implemented. sase-core LSP snippet tests now positively assert public %final plus %final:${1:instance} and %final(${1:instance}, ${2:instance}) with clause-local edits. sase parity harness covers public %final, shared catalog, ACE warm inventory, helper-bridge schema-v1, add/remove/none/docs/UTF-16, and failure degradation; helper payloads live in tests/_xprompt_directive_completion_parity_helpers.py so toobig stays under 1000 lines (parity file 835). ACE Ctrl-T panel test updated because public %final pushed %model off the visible page.

Combined-tree gates: just check-full fail-fast on pre-existing lint (feature flags) sase-ro / pluggable_finalizers; remaining lint green including toobig. just test: 2 failed / 35933 passed / 11 skipped, both pre-existing (sase-iv contract-manifest budget, sase-rv skills inventory). just test-visual: 347 failed / 434 passed / 1 skipped; both finalizer PNG nodes passed. The 347 are standing ACE header-chrome golden drift, corroborated on sase-r5 (+9); not rebaselined (sase-lo).

[2026-08-22T00:09:25Z · toobig-3d.split_file.src.sase.ace.tui.actions.agent_workflow._prompt_bar_save_xprompt.0] DISCOVERED ISSUE: During unrelated prompt-bar xprompt module-splitting verification on 2026-08-21, just check escalated to the full suite after just install and deterministically failed tests/ace/tui/widgets/test_directive_completion_interactions.py::test_ctrl_t_at_percent_opens_directive_panel plus tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_directive_name_rows_match because the Rust directive contract includes %final while ACE build_directive_completion_candidates omits it. Both failed again in an immediate serial rerun on the unchanged tree. The local diff only reorganizes save-xprompt modules. This is causally owned by the active %final directive completion epic; its latest land note says the combined tree updates these exact surfaces.

[2026-08-22T00:28:52Z · toobig-3d.split_file.src.sase.ace.tui.widgets._prompt_input_bar_actions.0] DISCOVERED ISSUE: Independent deterministic reproduction during unrelated _prompt_input_bar_actions.py module-splitting verification on 2026-08-21. just check escalated to the 2,233-test full scoped lane and failed tests/ace/tui/widgets/test_directive_completion_interactions.py::test_ctrl_t_at_percent_opens_directive_panel because the directive insertion set omitted %final; an immediate serial rerun of the exact node failed identically (1 failed in 1.55s). The local diff only extracts prompt-input submission, cancellation, and targeted insertion mixins and does not touch directive completion. This corroborates the existing 2026-08-22 note on this epic and belongs to its explicit %final completion scope; no standalone task created.

[2026-08-22T00:51:29Z · toobig-3d.split_file.src.sase.ace.tui.widgets._prompt_input_bar_stack_rendering.0] DISCOVERED ISSUE: Independent deterministic reproduction during unrelated _prompt_input_bar_stack_rendering.py module-splitting verification on 2026-08-21 at HEAD a2cbd9823967a1c5b5ecdf5e41aebb7ee9a8dc2c. just check escalated to 2,265 tests and failed tests/ace/tui/widgets/test_directive_completion_interactions.py::test_ctrl_t_at_percent_opens_directive_panel because ACE directive candidates omitted %final; an immediate serial rerun of the exact node failed identically. The local diff only extracts the prompt-stack separator widget and renames its cross-module types. This corroborates the two existing 2026-08-22 notes on this active %final directive-completion epic; no standalone task created.

[2026-08-22T01:15:10Z · toobig-3d.split_file.src.sase.ace.tui.widgets.directive_completion.0] DISCOVERED ISSUE: Independent deterministic reproduction during unrelated directive_completion.py module splitting on 2026-08-21 at HEAD e4ad4218c4feabe51795463870cf0048775075ce. just check escalated to the full scoped lane (2,399 tests) and failed tests/ace/tui/widgets/test_directive_completion_interactions.py::test_ctrl_t_at_percent_opens_directive_panel plus tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_directive_name_rows_match because ACE omitted %final. The parity node also failed in an immediate isolated rerun. The refactor preserves the old Python core-candidate call; linked sase-core HEAD 82a5e4a4 intentionally hides final through HIDDEN_COMPLETION_DIRECTIVES, while these later tests require public exposure. This corroborates the existing reports on this active %final completion epic; no standalone task created.

[2026-08-22T01:45:00Z · toobig-3d.split_file.src.sase.finalizers.declaration.0] DISCOVERED ISSUE: Independent deterministic reproduction during declaration.py module-split verification at HEAD 2ce7483f2581011148f3d9717a492e55dcec2a31. just check's full-suite escalation failed tests/ace/tui/widgets/test_directive_completion_interactions.py::test_ctrl_t_at_percent_opens_directive_panel because ACE directive-name candidates omitted %final; an immediate serial rerun failed identically, while sase_core_rs.directive_contract() still includes final. The local diff touches only finalizer declaration module organization. This corroborates the exact existing reports on this active %final completion epic; no standalone task created.

[2026-08-22T02:40:38Z · toobig-3d.split_file.src.sase.sidecar_ref_config.0] DISCOVERED ISSUE: Independent deterministic reproduction during sidecar_ref_config.py module-split verification at HEAD e1a03db1fbd4160fa34b8214aff999ac03880449 on 2026-08-21. The required just check escalated to the 7,561-item full scoped suite and failed only tests/ace/tui/widgets/test_directive_completion_interactions.py::test_ctrl_t_at_percent_opens_directive_panel after 7,559 passes / 1 skip because ACE directive candidates omitted %final; an immediate serial rerun of the exact node failed identically (1 failed in 1.39s). The local diff only splits src/sase/sidecar_ref_config.py into private constants, policy, and normalization modules and does not touch directives, completion, finalizers, or TUI prompt widgets. This corroborates the existing exact reports on this active %final directive-completion epic; no standalone task created.

[2026-08-22T05:45:09Z · toobig-3d.split_file.tests.test_xprompt_directive_completion_parity.0] DISCOVERED ISSUE: Independent deterministic reproduction during tests/test_xprompt_directive_completion_parity.py split verification on 2026-08-22. After required just install, focused parity verification failed tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_directive_name_rows_match because sase_core_rs.directive_contract() includes %final while ACE build_directive_completion_candidates('%') omits it; the exact node failed again in isolation. just check passed every lint/SASE/committed-plan gate and 585 scoped tests, failing only this same node. The refactor preserves the original assertion and candidate-building call and only separates tests/support code, so this corroborates the exact existing reports on this active %final completion epic; no standalone task created.

[2026-08-22T05:46:43Z · toobig-3d.split_file.tests.test_xprompt_directive_completion_parity.0] DISCOVERED ISSUE: Independent deterministic reproduction during tests/test_xprompt_directive_completion_parity.py split verification on 2026-08-22. After required just install, focused parity verification failed tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_directive_name_rows_match because sase_core_rs.directive_contract() includes %final while ACE build_directive_completion_candidates('%') omits it; the exact node failed again in isolation. just check passed every lint/SASE/committed-plan gate and 585 scoped tests, failing only this same node. The refactor preserves the original assertion and candidate-building call and only separates tests/support code, so this corroborates the exact existing reports on this active %final completion epic; no standalone task created.

[2026-08-22T11:12:29Z · sase-iu] DISCOVERED ISSUE: During bead sase-iu verification on 2026-08-22 at HEAD 3ab0c52dea38, just check after contract-manifest curation escalated to the full suite (rules: core-identity-changed, selection-tooling) and failed the existing %final directive completion group. Focused rerun of tests/ace/tui/widgets/test_directive_completion_interactions.py::test_ctrl_t_at_percent_opens_directive_panel plus tests/test_xprompt_directive_completion_parity.py and tests/test_xprompt_finalizer_completion_parity.py failed deterministically: ACE directive candidates still omitted %final, and LSP parity rows also fail because .venv/bin/sase-xprompt-lsp is missing after just install, while sase_core_rs.directive_contract() includes final. The local diff only touches contract manifest curation and a timezone guard optimization, not directive completion, LSP, finalizers, or ACE prompt widgets. This corroborates active epic sase-s0; no standalone task created.

[2026-08-22T11:36:44Z · 0ac] DISCOVERED ISSUE: Independent deterministic reproduction during prompt_completion_visible_editor implementation on 2026-08-22. After just install, just check escalated to the full suite (rules: core-identity-changed) and failed tests/ace/tui/widgets/test_directive_completion_interactions.py::test_ctrl_t_at_percent_opens_directive_panel because ACE directive insertions omitted %final (assert {'%final', '%model'} <= insertions). Immediate focused rerun of that node with xprompt/jinja/height neighbors failed identically (1 failed, 67 passed). The same full-suite run also failed the sase-xprompt-lsp parity nodes because .venv/bin/sase-xprompt-lsp is missing after just install. Local diff only adds nowrap/ellipsis on #prompt-completion plus height/PNG tests and does not touch directive catalogs, LSP, or %final. This corroborates the existing reports on this active %final completion epic; no stand

… and 4055 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-s0.1](sase-s0.1.md) | Shared finalizer completion and LSP contract | ✓ closed | medium | 2026-08-21 | 1 | 1 |
| [sase-s0.2](sase-s0.2.md) | Host catalog and ACE prompt experience | ✓ closed | medium | 2026-08-21 | 1 | 1 |
| [sase-s0.3](sase-s0.3.md) | Public exposure, parity, and release verification | ✓ closed | small | 2026-08-21 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["sase-s0: Beautiful and reliable final directive completion [in_progress]"]
    n1["sase-s0.1: Shared finalizer completion and LSP contract [closed]"]
    n2["sase-s0.2: Host catalog and ACE prompt experience [closed]"]
    n3["sase-s0.3: Public exposure, parity, and release verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-s0.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-s0.1/README.md) | [sase-s0.1](sase-s0.1.md) | 1 |
| [bbugyi200.athena.sase-s0.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-s0.2/README.md) | [sase-s0.2](sase-s0.2.md) | 1 |
| [bbugyi200.athena.sase-s0.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-s0.3/README.md) | [sase-s0.3](sase-s0.3.md) | 2 |
| [bbugyi200.athena.sase-s0.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-s0.land.md) | [sase-s0](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@0ec9bbe`](https://github.com/sase-org/sase-core/commit/0ec9bbe6b74024c454953d0deb7d4ebd5410cecf) | feat(editor): add finalizer catalog completion and LSP contract | [sase-s0.1](sase-s0.1.md) | 2026-08-21 16:57:47 EDT |
| sase | [`f88c9ed`](https://github.com/sase-org/sase/commit/f88c9eded9ea9b6395415d27ecd4a9babb5c970c) | feat(completion): add host %final catalog and ACE argument completion | [sase-s0.2](sase-s0.2.md) | 2026-08-21 17:46:53 EDT |
| sase | [`f618be6`](https://github.com/sase-org/sase/commit/f618be6a809dc0f13a62a2a0e8fba8ac26adc2af) | feat(completion): expose final directive completions | [sase-s0.3](sase-s0.3.md) | 2026-08-21 18:11:28 EDT |
| sase-core | [`sase-core@eca4d68`](https://github.com/sase-org/sase-core/commit/eca4d688a8efd66fdec512499d31c838aa294699) | feat(editor): expose final directive completion | [sase-s0.3](sase-s0.3.md) | 2026-08-21 18:13:56 EDT |
| sase | [`6ee4e1d`](https://github.com/sase-org/sase/commit/6ee4e1d3d26c35d3641de2e267f9297d94b236e1) | test(completion): cover ACE and LSP %final completion parity | [sase-s0](README.md) | 2026-08-21 19:36:51 EDT |
| sase-core | [`sase-core@82a5e4a`](https://github.com/sase-org/sase-core/commit/82a5e4a4331b6ec42760291e93706ce4d20df60c) | test(editor): expect final directive name and snippet completions | [sase-s0](README.md) | 2026-08-21 19:37:45 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1f7][1] | Check causal ownership of the finalizer completion worker result retained in cyclic garbage | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1f7/README.md

<!-- sase:referenced-by:end -->
