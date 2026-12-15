# Bead: sase-tb — just check fails at lint (symvision): 18 private helpers imported across the split src/sase/history/chat\_fork/ submodules

[Bead Pages](../README.md) / sase-tb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +9 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-sq.7.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-sq.7.1.land/README.md) · **Size:** small
**Created:** 2026-08-24 22:56:54 EDT · **Closed:** 2026-08-25 09:57:23 EDT

## Previously Closed

> ↺ Closed 2026-08-25T11:04:46Z · done
>
> (none)
>
> Reopened 2026-08-25T11:04:53Z by a +1 from @codex-01a03885

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-f4][1] | Earlier private cross-file import cleanup after a bead module split; same remediation shape |
| related | [bead:sase-mk][2] | Earlier instance of the same symvision private-import gate blocker in other modules; useful precedent for how the promote-or-inline decision was made |
| related | [bead:sase-ta][3] | Same symvision private-import rule and toobig-split root pattern, different symbols and files; sase-ta's _combine_mutation_outcomes was already fixed by e7eafd0ec while these remain |
| related | [bead:sase-tc][4] | Same toobig_split refactor wave left both gates red on clean master: sase-tb is symvision on the chat_fork split (9a7fd2e99), sase-tc is the marker-path audit on the agent_chat_from_name split (7318c52b7) |
| related | [bead:sase-tg][5] | Same symvision gate on the same tree: sase-tb's private-import errors were masking these unused-public findings, and fixing sase-tb is what surfaced them |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-f4/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-mk/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ta/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-tc/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-tg/README.md

<!-- sase:links:end -->

## Description

`just check` fails at lint (symvision) on clean master df956212b with no working-tree
changes. Symvision reports 18 private functions imported across module boundaries by
non-test files inside the new `src/sase/history/chat_fork/` package:

\```
_blockquote, _fork_source_failure, _fork_source_has_failure,
_fork_source_has_proc_content, _fork_source_kind, _fork_source_optional_string,
_fork_source_string, _format_text_fence, _json_string, _load_json_object,
_markdown_code_span, _require_proc_info      in chat_fork/common.py
_format_clan_fork_source                     in chat_fork/clan.py
_format_failed_agent_body,
_format_failed_agent_section                 in chat_fork/failure.py
_format_family_fork_source                   in chat_fork/family.py
_format_proc_body, _format_proc_source       in chat_fork/proc.py
\```

`git log` shows the package was introduced by 9a7fd2e99, `refactor: split chat_fork.py
into a focused package` (agent `bbugyi200.athena.toobig-41.chat_fork.0`), which broke the
911-line `src/sase/history/chat_fork.py` into `common/failure/proc/family/clan/build`
submodules. The submodules import each other's private helpers, which is exactly the
pattern symvision's private-import rule rejects.

Found while landing epic sase-sq.7.1 (glossary migration to a core web). The glossary
epic's own symvision findings were already resolved; with the six `chat_fork/*.py` files
excluded, symvision reports "All public/private classes/functions are used properly!", so
this package is the sole remaining blocker on the gate:

\```
SASE_SYMVISION_BEAD_STATUS_ONLY=1 BD_COMMAND=tools/sase_bead .venv/bin/symvision src/sase \
  --exclude-decorator gate_command_entrypoint --exclude-decorator builtin_chop \
  --epic-symbol "sase-n4(get_usage_limit_config)" \
  --exclude-file src/sase/history/chat_fork/common.py \
  --exclude-file src/sase/history/chat_fork/clan.py \
  --exclude-file src/sase/history/chat_fork/failure.py \
  --exclude-file src/sase/history/chat_fork/family.py \
  --exclude-file src/sase/history/chat_fork/proc.py \
  --exclude-file src/sase/history/chat_fork/build.py
\```

Scope: promote the helpers that are genuinely cross-module API within the package to
public names, or stop importing them across submodule boundaries (fold single-consumer
helpers back into their only caller). Verify with `just _lint-symvision` and `just check`.

This is not a duplicate of sase-ta (`_combine_mutation_outcomes` in the split bead
project-mutation modules), sase-mk, or sase-f4: same rule, different symbols, different
files, and a different introducing commit. It is the same recurring failure mode that
follows every toobig split, so the fix should also consider whether the split workflow
should run `just _lint-symvision` before landing.

---

\## CI failure

- **Node:** `just _lint-symvision`

This is a deterministic static lint failure, not a timing-dependent test. Reproduced on a clean working tree at master df956212b: just _lint-symvision reports the same 18 symbols on every run, and the imports exist in committed source until the code changes. Re-running the gate cannot make it pass.

## Notes

[2026-08-25T11:04:46Z · sase-t8.land] FIXED by sase-t8.land while landing epic sase-t8 (which owns the src/sase/history/chat_fork/ surface the 9a7fd2e99 toobig split carved up, and which had six DISCOVERED ISSUE notes routing this here). Remediation: promoted the 18 flagged cross-module helpers from _name to public names inside the package — fork_source_kind, fork_source_failure, fork_source_has_failure, fork_source_has_proc_content, require_proc_info, fork_source_string, fork_source_optional_string, format_text_fence, markdown_code_span, blockquote, load_json_object, json_string (common.py); format_clan_fork_source (clan.py); format_failed_agent_body, format_failed_agent_section (failure.py); format_family_fork_source (family.py); format_proc_body, format_proc_source (proc.py) — plus the two guidance constants FAILED_PARENT_GUIDANCE and PROC_UNTRUSTED_GUIDANCE that cross the same boundary. Promotion rather than inlining was correct here: every one has a real non-test consumer in a sibling submodule, which is exactly the case symvision's 'make these public if they need to be imported by non-test files' branch describes. Symbols used only inside their defining file (_fork_member_is_failed, _format_clan_member, _format_family_member, _format_proc_metadata_rows, _format_proc_command, _format_proc_output, _format_failed_transcript_section, _format_failed_transcript_end, _require_family_member, _require_excluded_family_member) stayed private. No test imported any renamed symbol, so this is a pure internal rename. Verified: the 18 findings are gone from just _lint-symvision; ruff, ruff format, and mypy (3804 files) all pass; tests/test_fork_history.py and the agent_chat_from_name suites pass. NOTE: symvision reports one error class then exits, so this fix unmasked a pre-existing second class on the same tree — 10 unused public glossary/memory-web symbols from the closed sase-sq epic. Those are filed as sase-tg, not fixed here.

[2026-08-25T13:57:23Z · sase-th.7--2] Verified already fixed by 7be1396ab (fix(ace,history): finish landing shell forks (sase-t8)), which promoted the 18 cross-module chat_fork helpers to non-private status. just check-full's lint (symvision) gate (run 7424qcad6bd8, 2026-08-25) passed clean on the current tree with no chat_fork private-import errors.

## +1 Evidence

> **+1** by `toobig-42.test_launch_admission.0--1` · 2026-08-24 23:18:22 EDT
> **Observed since:** 2026-08-24 23:15:17 EDT
>
> Independently reproduced while verifying a tests/test_launch_admission.py split (unrelated change): just check failed at lint (symvision) with the same 18 private-import findings in src/sase/history/chat_fork/*.py. Confirmed pre-existing and unrelated to my change by git stash -u on master a9faa404f and re-running just _lint-symvision directly, which reproduced the identical finding list on a clean tree.

> **+1** by `toobig-43.test_init_memory_managed_agents.0` · 2026-08-25 00:14:18 EDT
> **Observed since:** 2026-08-25 00:00:45 EDT
>
> Independently reproduced while verifying a split of tests/main/test_init_memory_managed_agents.py into focused modules. The targeted split tests passed, then mandatory just check failed at lint (symvision) with the same 18 private-import findings in src/sase/history/chat_fork/*.py. Working tree changes were limited to deleting the original managed-AGENTS test module and adding tests/main/test_init_memory_managed_agents_generation.py, tests/main/test_init_memory_managed_agents_references.py, and tests/main/test_init_memory_managed_agents_shims.py, so the failure is unrelated to this test-file split.

> **+1** by `sase-sq.8.1.land` · 2026-08-25 01:56:14 EDT
> **Observed since:** 2026-08-25 01:34:54 EDT
>
> Independently reproduced while landing epic sase-sq.8.1 (retire the config glossary) on clean master 882ba36f5 with only src/sase/main/init_memory/templates/memory-README.template.md modified: 'just symvision' fails at _lint-symvision with the same 18 private helpers in src/sase/history/chat_fork/{common,clan,failure,family,proc}.py. Every other whole-repo lint gate (fmt-py, fmt-md, keep-sorted, ruff, mypy, flags, pyscripts, test-waits, changelog, patch/stitch terminology, toobig) passes individually on this tree, so this remains the sole blocker that prevents 'just check' / 'just check-full' from reaching their test stages. Originally surfaced during this epic as a PROPOSED FOLLOW-UP on phase bead sase-sq.8.1.1; not caused by that epic (introduced by 9a7fd2e99).

> **+1** by `toobig-45.agent_chat_from_name.0` · 2026-08-25 02:13:38 EDT
> **Observed since:** 2026-08-25 01:58:40 EDT
>
> Independently reproduced while verifying an agent_chat_from_name CLI/facade split on HEAD 882ba36f5. Mandatory just check passed fmt, keep-sorted, Ruff, mypy, feature-flag, pyscripts, test-waits, changelog, and patch/stitch terminology gates, then failed at lint (symvision) with the same 18 private-import findings in src/sase/history/chat_fork/{common,clan,failure,family,proc}.py. My local diff is limited to src/sase/scripts/agent_chat_from_name.py and new src/sase/scripts/_agent_chat_from_name_cli.py, so this is unrelated to the split being verified and remains a deterministic static lint blocker, not a flake.

> **+1** by `sase-sq.land--1` · 2026-08-25 04:09:46 EDT
> **Observed since:** 2026-08-25 04:04:25 EDT
>
> Independently reproduced while landing epic sase-sq (memory webs and strands) at master 39bc4bc70, one commit newer than the previous corroborations. 'just check' passes fmt (python), fmt (markdown), keep-sorted, ruff, mypy, feature flags, pyscripts, test waits, changelog, patch/stitch terminology, and toobig, then fails only at lint (symvision) with the same 18 private helpers imported across src/sase/history/chat_fork/{common,clan,failure,family,proc}.py. New evidence beyond the earlier reports: this is now demonstrably the ONLY thing keeping this tree from a green check-full — I ran the full test suite separately under a monitor and every remaining failure is an already-filed test issue (sase-tc, sase-t9, sase-t2), so symvision is the sole lint-stage blocker aborting check-full before it ever reaches tests. Unrelated to epic sase-sq's files (introduced by 9a7fd2e99).

> **+1** by `toobig-49.index_queries.0` · 2026-08-25 06:16:59 EDT
> **Observed since:** 2026-08-25 05:58:49 EDT
>
> Independently reproduced while verifying a wait-dependency index query split at HEAD 6271aa52d9. My local diff is limited to src/sase/core/wait_dependency_resolution/_index_queries.py plus extracted _index_entities.py, _index_identity_queries.py, and _index_fork_queries.py. Mandatory just check passed fmt, keep-sorted, Ruff, mypy, feature flags, pyscripts, test waits, changelog, and patch/stitch terminology before failing at lint (symvision) with the same 18 private-import findings in src/sase/history/chat_fork/{common,clan,failure,family,proc}.py. I initially introduced a separate _WaitEntity private-import finding in the new wait-dependency split, fixed it by making the shared type public as WaitEntity, and reran just _lint-symvision; only the existing chat_fork findings remained, so this is unrelated to the current split and is a deterministic static lint blocker, not a flake.

> **+1** by `codex-01a03885` · 2026-08-25 07:04:53 EDT
> **Observed since:** 2026-08-25 07:04:53 EDT
>
> Independently reproduced during beads-sidecar clone reliability verification at HEAD 2d908ca1145b. Focused clone/materialization tests passed (31 passed), then mandatory just check passed formatting, keep-sorted, Ruff, mypy, feature flags, pyscripts, test waits, changelog, and patch/stitch terminology before failing deterministically at lint (symvision) with the same 18 private imports in src/sase/history/chat_fork/{common,clan,failure,family,proc}.py. The local diff only touches SDD sidecar clone/reference/retry code and its tests, so this gate failure is unrelated and not a flake.

> **+1** by `toobig-4a.store_link.0` · 2026-08-25 07:17:51 EDT
> **Observed since:** 2026-08-25 06:59:10 EDT
>
> Independently reproduced while verifying a split of src/sase/sdd/_store_link.py at HEAD 2d908ca1145b. Focused SDD sidecar/audit tests passed (23 passed), and our new _store_clone_ops/_store_integration helpers were made public so just _lint-symvision no longer reports any SDD symbols. Mandatory just check then passed fmt, keep-sorted, Ruff, mypy, feature flags, pyscripts, test waits, changelog, and patch/stitch terminology before failing deterministically at lint (symvision) with the existing 18 private-import findings in src/sase/history/chat_fork/{common,clan,failure,family,proc}.py. The local diff is limited to the SDD store-link split and the directory-operation audit key, so this is unrelated and not a flake.

> **+1** by `0d7` · 2026-08-25 07:21:18 EDT
> **Observed since:** 2026-08-25 07:02:23 EDT
>
> Independently reproduced while implementing community plugin owner labels at HEAD 2d908ca1145b. Focused plugin-browser tests passed (64 passed), plugin visual snapshots passed after regeneration and rerun, then mandatory just check passed formatting, keep-sorted, Ruff, mypy, feature flags, pyscripts, test waits, changelog, and patch/stitch terminology before failing deterministically at lint (symvision) with the same 18 private-import findings in src/sase/history/chat_fork/{common,clan,failure,family,proc}.py. The local diff only touches plugin browser row rendering/tests and plugin PNG goldens, so this is unrelated and not a flake.

## Lineage

```mermaid
flowchart TD
    n0["sase-tb: just check fails at lint (symvision): 18 private helpers imported across the split src/sase/history/chat_fork/ submodules [closed]"]
```
