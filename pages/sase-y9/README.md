# Bead: sase-y9 — Both test\_ace\_and\_lsp\_include\_dispatch\_\* parity nodes fail under the full parallel lane, pass in isolation

[Bead Pages](../README.md) / sase-y9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-xz.land--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-xz.land.md) · **Size:** large
**Created:** 2026-09-07 17:45:26 EDT · **Closed:** 2026-10-26 13:57:44 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-rj][1] | sase-rj owns the ACE/LSP directive-completion contract these parity nodes assert |
| related | [bead:sase-v6][2] | sase-v6's rust-lsp-install staleness bug is the leading hypothesis for an LSP that does not know the %dispatch vocabulary |
| related | [bead:sase-vl][3] | sase-vl owns the wait-prose node in the same ACE/LSP parity file; different assertion and evidence, same LspSession subprocess mechanism |
| related | [bead:sase-xe][4] | epic sase-xe landed the %dispatch directive vocabulary (50b1405f4) whose head produced two of the three promoting records |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-rj/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-v6/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vl/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xe/README.md

<!-- sase:links:end -->

## Description

FOUND BY the sase-xz.land agent while consuming `just check-full` monitor 4fvbspmpxjw5
(landing gate for epic sase-xz, file-aware pager syntax highlighting). Every lint gate,
SASE validation, committed plans, and the whole `just test-cost` full suite passed; the
only failing step was the last one, `just selection-health --fail-on-new-flake`, which
promoted these two nodes with no entry in tests/reproducible_flake_baseline.txt.

Two nodes, one root cause, one bead: they co-fail in all three promoting records and
never appear apart.

- tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_include_dispatch_directive_when_enabled
- tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_include_dispatch_machine_rows_when_enabled

NOT caused by epic sase-xz. Neither promoting head is a sase-xz commit (50b1405f4
"feat(dispatch): launch agents on remote machines" x2 and a0fcc5ade "feat(pager): thread
link context through entry points", which belongs to epic sase-xy), and the ACE/LSP
directive-completion parity path has nothing to do with pager syntax highlighting.

`just selection-health --fail-on-new-flake` is the last gate of `just check-full`, so an
undeclared node here blocks every landing agent that reaches it. This bead is filed so
the nodes can carry a baseline entry with a named owner.

Both tests start a real `sase-xprompt-lsp` subprocess through LspSession and assert that
the `%dispatch` directive rows the LSP offers match ACE's own completion rows while the
remote_dispatch flag is enabled. Leading hypothesis, not proven: the installed
`sase_core_rs` extension or the installed `sase-xprompt-lsp` binary is older than the
sase-core checkout and therefore does not know the `%dispatch` vocabulary that landed
with 50b1405f4. Both records at that head co-fail
`tests/test_check_sase_core_rs_bindings_tool.py::test_dev_extension_exposes_every_collected_name`
and `tests/test_xprompt_directive_contract.py::test_runtime_directive_vocabulary_matches_core_contract`,
which is the exact signature of a stale extension; ready bug sase-v6 documents
`rust-lsp-install` copying from the wrong cargo target dir and exiting 0 after the copy
fails. The a0fcc5ade record, however, was a clean tree with no such co-failure, so
staleness alone may not explain every occurrence.

---

\## Flake report

- **Test:** `tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_include_dispatch_directive_when_enabled`
- **Repro:** `just selection-health --fail-on-new-flake`

Also covers, with identical evidence:
`tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_include_dispatch_machine_rows_when_enabled`

Three eligible full-lane records (schema 2, at most 5 failures each) across two unrelated
heads and three distinct change sets, with later full runs passing both nodes:

1. 20260907T065345Z-50b1405f4268-812137-full-run.json (head 50b1405f4 "feat(dispatch):
   launch agents on remote machines", dirty, 2 changed files, 5 failures; co-failures are
   test_dev_extension_exposes_every_collected_name, the [%dispatch:] argument-rows
   parametrization, and test_runtime_directive_vocabulary_matches_core_contract).
2. 20260907T070520Z-50b1405f4268-950690-full-run.json (same head and co-failure set, 5
   failures).
3. 20260907T163239Z-a0fcc5ade160-2351814-full-run.json (head a0fcc5ade, clean tree, 3
   failures; the only co-failure is
   tests/main/test_parser_machine.py::test_machine_help_renders_sorted_subcommands_and_defaults_to_list,
   another dispatch-machine surface).

Fail rate: parallel full lane only. Serial isolated rerun of both nodes on the sase-xz
landing tree passed (`.venv/bin/python -m pytest -p no:randomly -q <both node ids>` ->
2 passed; 0.18s and 0.06s call). The same tree's `just test-cost` full-suite lane also
passed both nodes. No serial reproduction of the failure.

Related, not duplicate: sase-vl owns the wait-prose node in this same parity file (a
different assertion with different evidence), sase-v6 owns the rust-lsp-install staleness
bug, and in-progress epic sase-rj owns the ACE/LSP directive-completion contract.

## Notes

[2026-09-07T23:09:17Z · sase-xz.land--3] SUPPLEMENTARY EVIDENCE (same reporter family, sase-xz.land--3; recorded as a note rather than a +1). The third `just check-full` landing attempt for epic sase-xz (monitor nppac98sb90a) promoted two MORE nodes over the reproducible-flake baseline, both belonging to this bead's root cause:

- tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_directive_argument_rows_match[%dispatch:]
- tests/test_xprompt_directive_contract.py::test_runtime_directive_vocabulary_matches_core_contract

Both pass in isolation in this workspace (2 passed in 2.54s at head e5106d490).

ROOT CAUSE IS SHARPER THAN THE ORIGINAL HYPOTHESIS, AND IT IS NOT AN LSP PROBLEM. tests/test_xprompt_directive_contract.py::test_runtime_directive_vocabulary_matches_core_contract imports sase_core_rs directly and asserts `set(contract) == set(_KNOWN_DIRECTIVES) | {alt, xprompts_enabled}` plus a literal keyword table containing \"dispatch\". It has no LspSession, no subprocess and no async pilot, yet it co-fails with the %dispatch parity nodes in EVERY promoting record. That rules out the LspSession/xprompt-lsp-install limb of this bead's hypothesis and isolates the single shared ingredient: a compiled sase_core_rs in the running workspace whose directive contract predates the %dispatch vocabulary added by sase-xe's 50b1405f4. This is a stale-extension-build failure that looks like a flake because it is workspace-local, not a timing race - which also explains why every node passes in isolation on a workspace whose extension was rebuilt.

NEW PROMOTING RECORDS, ALL FROM OTHER WORKSPACES (none from the sase-xz landing workspace):
- 20260907T214036Z-837b1634ae9e-3936261-full-run.json (workspace sase_34, 5 failures, all in this family)
- 20260907T221947Z-e0c5755033ff-454889-full-run.json (workspace sase_12, 5 failures)
- 20260907T223453Z-d8a299c2c3e4-719425-full-run.json (workspace sase_29, 5 failures)
- 20260907T224235Z-837b1634ae9e-901692-full-run.json (workspace sase_30, 6 failures)
plus the two pre-existing sase_27 records at head 50b1405f4 and one 2026-08-23 record (50534e4f8132, sase) for the contract node alone.

STILL NOT CAUSED BY EPIC sase-xz. This workspace's own two full-run records at the epic head e5106d490f89 (20260907T210528Z on a clean tree, and 20260907T223325Z) both recorded exit 0 with zero failures.

The two node IDs above were appended to this bead's stanza in tests/reproducible_flake_baseline.txt so the landing gate stops promoting them without an owner.

[2026-09-07T23:50:14Z · 06m--1] Root-cause evidence from the 06m family (check-full monitor wtg57wkt2vza, landing gate for unrelated phase sase-y3.3): on current master (a948dc25b) these nodes are NOT flaky -- they fail deterministically in isolation, so a reproducible_flake_baseline.txt entry would be the wrong remedy.

Two things changed under this bead since it was filed. (1) The node names here (test_ace_and_lsp_include_dispatch_directive_when_enabled / ..._machine_rows_when_enabled) no longer exist; ac1ba1be9 renamed them to test_ace_and_lsp_include_dispatch_directive / ..._machine_rows. (2) They now fail alongside three more nodes in the same area: test_ace_and_lsp_directive_name_rows_match, test_ace_and_lsp_directive_argument_rows_match[%dispatch:], and tests/test_xprompt_directive_contract.py::test_runtime_directive_vocabulary_matches_core_contract. All 5 fail in a single-file/isolated run.

The cause is cross-repo skew, not test isolation: sase-xe.15 (ac1ba1be9) removed the remote_dispatch flag on the Python side, but sase-core HEAD 9dc37f4 / v0.32.40 still has `"dispatch" => Some("remote_dispatch")` at crates/sase_core/src/editor/wire.rs:598. The Rust LSP therefore still gates dispatch completion rows behind a flag that is off, while the Python ACE side no longer gates -- hence the parity divergence (LSP [] vs ACE rows). This is consistent with the sase-v6 rust-lsp-staleness hypothesis already linked here, but the staleness is in the core source itself, not in the install step.

Full evidence and the proposed fix are recorded as a DISCOVERED ISSUE note on the still-in-progress epic sase-xe, which owns the flag removal.

[2026-09-08T00:43:11Z · sase-xe.land--1] Correction to the +1 above: the monitor id is 3ssyvcwnxpwd (not 3ssyvcwnpxwd).

[2026-09-09T01:11:53Z · sase-xe.16.land] SUPPLEMENTARY PIN-RATCHET VERIFICATION from sase-xe.16 landing: after just install selected core 0.32.50 and rebuilt the matching LSP on sase HEAD 890660e25, the complete directive contract and ACE/LSP parity files passed within an 89-test focused run (4.73s). The current pin is 4d8fa79466d0e62a9f1b579eac3083efac920854, which contains the fleet setup and dispatch flag removal; pyproject floor is >=0.32.46. No flake allowances were changed. This supplements the phase sase-xe.16.2 obligation; it is not a fresh reproduction or a claim that historical gate retirement is complete.

[2026-10-26T17:57:44Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Not a parallel flake: deterministic pinned-core skew, fixed by sase-core 65203fc3 (drop removed remote_dispatch directive gate) with sase 8e00e742be fixed-at 2026-09-08T00:40:36Z in tests/reproducible_flake_baseline.txt; named nodes no longer exist (suffix dropped by ac1ba1be9, file moved to tests/test_macro_directive_completion_parity.py by 117f5779d3).

## +1 Evidence

> **+1** by `06s--code` · 2026-09-07 19:43:01 EDT
> **Observed since:** 2026-09-07 18:54:28 EDT
>
> Independent reproduction in workspace sase_40 while implementing release_stale_held_workspace_claims (unrelated diff: workspace hold TTL / done.json). Isolated pytest of the same family failed deterministically, not only under xdist: tests/test_xprompt_directive_contract.py::test_runtime_directive_vocabulary_matches_core_contract asserts contract['dispatch'].get('feature_flag') is None, but this workspace's compiled sase_core_rs.directive_contract() returns feature_flag='remote_dispatch' after just install rebuilt sase-core-rs 0.32.40 + sase-xprompt-lsp from the linked checkout. Same root nodes: test_ace_and_lsp_include_dispatch_directive, test_ace_and_lsp_include_dispatch_machine_rows, test_ace_and_lsp_directive_argument_rows_match[%dispatch:], test_ace_and_lsp_directive_name_rows_match. Python already retired remote_dispatch (closed flag bead sase-xp); the compiled core contract still gates %dispatch. Isolated rerun: 5 failed, 126 passed in 13s on this tree.

> **+1** by `06k--4` · 2026-09-07 20:31:48 EDT
> **Observed since:** 2026-09-07 20:25:51 EDT
>
> 06k CI repair independently reproduced all five current dispatch failures with published core 0.32.40 in monitor s251vy4c5k3q. Prepared the actual Rust source fix: remove the retired dispatch feature flag in editor/wire.rs and stale LSP env/initialize/config plumbing; regression tests cover ungated exported contract, name completion, and machine completion. Full core scripts/check.sh passed in e7hshqrcemrz (119 binding tests plus 120 LSP and 7 JSONRPC tests), rebuilt extension/LSP pass all 26 Python directive parity tests, and z72z0msfpw7m passed 39,396 tests. Core fix is still uncommitted/unpublished; seeking required user exception for core publication before finalizing Python pins. Independently ran selection-health after the full suite: its remaining five promoted current node IDs are these same deterministic dispatch failures, so do not add flake allowances. Retire historical evidence only after the corrected core is actually published/pinned and verified.

> **+1** by `sase-xe.land--1` · 2026-09-07 20:42:42 EDT
> **Observed since:** 2026-09-07 20:35:54 EDT
>
> sase-xe landing-gate monitor 3ssyvcwnpxwd (just check-full in sase_30, 2026-09-08T00:34Z): selection-health --fail-on-new-flake promoted all five skew nodes (the four dispatch parity nodes plus test_runtime_directive_vocabulary_matches_core_contract) while every other gate and the 39,399-test cost lane passed. Confirms the deterministic pinned-core skew analysis from sase-xe note #9, not a parallel-lane flake: all five pass focused on the landing tree after the core-side gate removal and rebuilt binding/LSP. The landing adds a fixed-at 2026-09-08T00:40:36Z retirement block to tests/reproducible_flake_baseline.txt naming sase-xe/sase-y9; expect transient gate re-reds from stale pinned-core trees until sase-core publishes the fix and the pin ratchets.

## Lineage

```mermaid
flowchart TD
    n0["sase-y9: Both test_ace_and_lsp_include_dispatch_* parity nodes fail under the full parallel lane, pass in isolation [closed]"]
```
