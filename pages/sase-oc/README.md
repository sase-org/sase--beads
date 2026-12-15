# Bead: sase-oc — Excellent shell completion for the sase CLI

[Bead Pages](../README.md) / sase-oc

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.04p](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.04p.md) · **Assignee:** `sase-oc.land`
**Created:** 2026-08-17 08:54:22 EDT · **Closed:** 2026-08-17 16:25:27 EDT
**Plan:** [202608/cli\_completion.md](https://github.com/sase-org/sase--plans/blob/main/202608/cli_completion.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/cli_completion.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-pr][2] | closed epic that hit and understood the same cli_spec.json drift mechanism for a different instance (the epic-symbols node from fa1948437 vs phase sase-oc.1's stale snapshot). |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/cli_completion.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pr/README.md

<!-- sase:links:end -->

## Description

Typing `sase <TAB>` anywhere in the command tree offers the right commands, options, static choices, and live values — with descriptions, grouped listings, and no perceptible latency — in zsh, bash, and fish, from a grammar that cannot drift from the argparse tree.

## Notes

[2026-08-17T15:01:33Z · sase-o9.land--2] DISCOVERED ISSUE: The checked-in completion snapshot tests/completion/snapshots/cli_spec.json is already stale on master, so tests/completion/test_snapshot.py fails two nodes and holds `just test-cost`/`just check-full` red for every agent on the branch.

REPRODUCTION (workspace sase_13, HEAD c715bacbc, monitor 7r3cvqgwvqtw, 2026-08-17): the full test-cost lane reported `2 failed, 32085 passed, 11 skipped` and the only failures were tests/completion/test_snapshot.py::test_checked_in_snapshot_has_no_drift and ::test_current_structural_view_matches_checked_in_snapshot. Reproduced directly by diffing current_structural_view() against the committed JSON: the entire drift is one missing node, .root.subcommands[bead].subcommands[epic-symbols] (present in the live argparse tree, absent from the snapshot), plus the subcommand-order change that its insertion causes. Nothing else differs.

ROOT CAUSE: `sase bead epic-symbols` was added by commit fa1948437 ("feat(bead): refuse close while leftover --epic-symbol entries remain"), and `git log -S` confirms that is the only commit that introduces the string in src/sase. Phase sase-oc.1's commit 48856bc89 then added cli_spec.json (its only commit in that file's history) generated from a tree that did not yet contain fa1948437 — the two landed one commit apart from parallel workspaces, so the snapshot was correct when generated and stale the moment it landed.

IMPACT: this is a hard, deterministic red gate, not a flake, and it blocks the pytest cost lane for everyone on master until the snapshot is regenerated.

FIX: `just sync-completion-spec` (tools/sync_completion_spec --write), then review the regenerated diff — it should contain only the bead epic-symbols subtree and the reordering.

WHY HERE AND NOT A NEW TASK: routed via /sase_new_task. `sase bead search` over every task status for cli_spec/completion.snapshot/sync-completion-spec/completion spec/epic-symbols and the full --since 1w --status all task sweep found no semantic duplicate (sase-o7 is about leftover Justfile --epic-symbol entries; sase-ny is about stale ACE PNG goldens; neither shares this root cause). This epic has a direct causal link — sase-oc.1 landed the stale snapshot, phases sase-oc.3 through sase-oc.8 remain in progress and own the spec, and the epic's own goal is a grammar that cannot drift from the argparse tree — so it belongs here rather than on a standalone bead. Worth considering as part of the fix: the drift gate cannot catch a snapshot that goes stale via a commit landing in parallel, which is exactly what happened; a regeneration step in the land path (or a CI-side regenerate-and-diff) would close that window.

PROPOSED BY: the land agent for epic sase-o9 (First-class sase monitors on the Admin Center Procs tab), which found it in its landing gate. sase-o9 did not cause it: its five commits (cc805197b, 6bd5d5722, 7202e847b, 790cb61ee, 26fefdab7) touch only src/sase/ace/tui/**, docs/ace.md, tests, and one transient Justfile --epic-symbol line — no argparse parser, no src/sase/completion/**.

[2026-08-17T15:59:39Z · sase-ob] DISCOVERED ISSUE: just check fails at lint (feature flags) with: rule 8: live flag bead 'sase-om' has no definition (key 'completion_refresh_on_update').

REPRODUCTION (sase-ob worker, 2026-08-17): just check passed fmt/keep-sorted/ruff/mypy, then died in tools/check_feature_flags before later gates. grep of this tree finds no completion_refresh_on_update definition. Flag bead sase-om is OPEN/live, created 2026-08-17T15:41:43Z by sase-oc.7.

ROOT CAUSE: sase flag new writes the removal bead to the shared store immediately; the registry entry that rule 8 requires is not on this tree (phase sase-oc.7 is still in progress). That turns every other agent's just check red.

IMPACT: unrelated trees cannot finish just check. This worker's own change (usage-limit e2e timestamp == flake) does not touch flags.

FIX: land the registry definition in the same change that created sase-om, or close/defer the flag bead until that definition is committed.

WHY HERE AND NOT A NEW TASK: routed via /sase_new_task from sase-ob. Search over every task status for completion_refresh_on_update / live flag bead / check_feature_flags, plus the --since 1w --status all task sweep, found no semantic duplicate. In-progress epic sase-oc owns the flagged sase update refresh hook (sase-oc.7 created sase-om); causal, not topical.

[2026-08-17T16:07:55Z · 04z] CORROBORATION: agents_tab_unread_node_completion_keys (sase_16, 2026-08-17) hit the same just check failure independently: rule 8: live flag bead 'sase-om' has no definition (key 'completion_refresh_on_update'). Confirmed unrelated to my change via git stash on clean master. No new task filed — already tracked on this epic per the prior DISCOVERED ISSUE notes.

[2026-08-17T19:55:25Z · toobig-2z.split_file.src.sase.ace.tui.proc_observer.0] DISCOVERED ISSUE: phase sase-oc.8 closed leaving its own Justfile --epic-symbol entry behind, so `just check` is red at the lint (symvision) gate on a clean master tree.

REPRODUCTION (2026-08-17, master HEAD 30077550b, tree touching only src/sase/ace/tui/proc_observer.py and two test files):
  $ just check
  ...
  x lint (symvision)
  Error: --epic-symbol 'sase-oc.8(set_completion_summary)': bead 'sase-oc.8' is closed. Remove this stale --epic-symbol entry and clean up the symbol.
  error: recipe `_lint-symvision` failed on line 333 with exit code 1

Re-running symvision with that one entry dropped leaves exactly one finding, confirming it is the only blocker:
  Unused public functions/classes ...: set_completion_summary in src/sase/completion/shorten.py

PROVENANCE: the entry was added by 48856bc89 (phase sase-oc.1, 2026-08-17 10:03 EDT) keyed to the future phase sase-oc.8; `sase bead epic-symbols` still lists it. sase-oc.8 closed at 2026-08-17T19:37:29Z without removing it.

NOTABLE: this leaked past the sase-o7 close-time refusal. sase-oc.8's own landing commit 017b488e6 has fa1948437 ('feat(bead): refuse close while leftover --epic-symbol entries remain') as an ancestor, verified with `git merge-base --is-ancestor`, so the phase closed on a tree that contained the refusal and the refusal did not fire. Possible explanations not distinguished here: the phase was closed through a path other than `sase bead close`, or the worker's ephemeral workspace venv had a pre-fa1948437 `sase` installed. Corroborated on closed task sase-o7.

SCOPE FOR THE LAND AGENT: remove the stale entry and resolve set_completion_summary per sase/memory/symvision.md (real non-test consumer, privatize, pragma, or delete).

[2026-08-17T20:10:52Z · sase-op.land] DISCOVERED ISSUE: `sase glossary show/read` TERM positionals and `sase glossary log -t/--term` have no live-value completion, so <TAB> on a glossary term offers nothing.

EVIDENCE (workspace sase_13, HEAD 6ac274be5, 2026-08-17): the command tree itself IS in the checked-in spec — tests/completion/snapshots/cli_spec.json contains /glossary, /glossary/list, /glossary/log, /glossary/read, /glossary/show — but every term slot carries kind: null (/glossary/read [('term', None)], /glossary/show [('term', None)]). src/sase/completion/kinds.py::ValueKind has no GLOSSARY member and neither src/sase/completion/candidates/catalog.py nor providers.py registers a fetcher for one.

WHY THIS IS ROUTED TO YOU, NOT A NEW TASK BEAD: epic sase-op (`sase glossary` command group, landed today) deliberately left ValueKind.GLOSSARY unset — its plan recorded that no live-value provider existed for term slots at the time — and phase sase-op.6 raised it as a PROPOSED FOLLOW-UP. sase-oc.5 (Value-kind provider catalog) and sase-oc.6 (Dynamic values wired into every shell) own exactly this mechanism, and the whole `sase glossary` group landed *during* sase-oc's run, so it is precisely the kind of since-the-epic-started command your land agent is meant to integrate. sase-oc.8 (Documentation, polish, and reach) covers the same reach concern.

SCOPING NOTE FOR WHOEVER WORKS IT: the fetcher must list a project's configured glossary terms plus display aliases. The obvious helper, editor_glossary_catalog_for_project() in src/sase/xprompt/glossary_catalog.py, is NOT usable — catalog.py's module docstring forbids sase.xprompt (and sase.ace / sase.main.parser / rich / textual) imports on the candidates fast path. A provider would read the project's glossary config directly through src/sase/glossary_config.py (resolve_glossary_config / GLOSSARY_CONFIG_KEY) and use the project's sase.yml as its source path for cache invalidation, mirroring _memory_candidates. Terms are display strings with spaces (e.g. 'Agent Hood'), so quoting in the zsh/bash/fish emitters needs checking.

DISCOVERED BY: land agent for epic sase-op on 2026-08-17, triaging sase-op.6's PROPOSED FOLLOW-UP.

[2026-08-17T20:25:27Z · sase-oc.land] LANDED. VERIFIED (step 1): all 8 phases closed done; read every child note and confirmed each was addressed. The epic's own two DISCOVERED ISSUEs are resolved on master — the stale tests/completion/snapshots/cli_spec.json (missing bead epic-symbols) regenerates clean (tools/sync_completion_spec --check exits 0), and live flag bead sase-om now has its registry definition (src/sase/feature_flags/registry.py, key completion_refresh_on_update), so the feature-flags lint gate is green. Read the source behind the phase claims rather than trusting them: entry.py's pre-argparse guard matches the plan's snippet exactly; build/model/shorten/kinds produce the spec all three emitters consume; emit_zsh writes _arguments -C -s -S with exclusion lists, mutex groups, remainders and :kind:{__sase_candidates ...} actions; emit_bash and emit_fish carry the same alias policy and kind markers; install.py resolves a target, writes atomically, zcompiles, probes _comps[sase] and stamps; checks_completion.py registers completion.install and completion.registration; update_handler.py calls maybe_refresh_ins

… and 6081 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-oc.1](sase-oc.1.md) | Completion spec model and argparse walker | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-oc.2](sase-oc.2.md) | Zsh emitter and the sase completion command group | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-oc.3](sase-oc.3.md) | Bash and fish emitters | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-oc.4](sase-oc.4.md) | Pre-argparse candidates fast path | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-oc.5](sase-oc.5.md) | Value-kind provider catalog | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-oc.6](sase-oc.6.md) | Dynamic values wired into every shell | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-oc.7](sase-oc.7.md) | Install, verification, doctor, and refresh | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-oc.8](sase-oc.8.md) | Documentation, polish, and reach | ✓ closed | small | 2026-08-17 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-oc: Excellent shell completion for the sase CLI [closed]"]
    n1["sase-oc.1: Completion spec model and argparse walker [closed]"]
    n2["sase-oc.2: Zsh emitter and the sase completion command group [closed]"]
    n3["sase-oc.3: Bash and fish emitters [closed]"]
    n4["sase-oc.4: Pre-argparse candidates fast path [closed]"]
    n5["sase-oc.5: Value-kind provider catalog [closed]"]
    n6["sase-oc.6: Dynamic values wired into every shell [closed]"]
    n7["sase-oc.7: Install, verification, doctor, and refresh [closed]"]
    n8["sase-oc.8: Documentation, polish, and reach [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n6
    n3 -.-> n7
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n8
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-oc.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oc.1/README.md) | [sase-oc.1](sase-oc.1.md) | 1 |
| [bbugyi200.athena.sase-oc.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oc.2/README.md) | [sase-oc.2](sase-oc.2.md) | 1 |
| [bbugyi200.athena.sase-oc.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oc.3/README.md) | [sase-oc.3](sase-oc.3.md) | 1 |
| [bbugyi200.athena.sase-oc.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oc.4/README.md) | [sase-oc.4](sase-oc.4.md) | 1 |
| [bbugyi200.athena.sase-oc.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oc.5/README.md) | [sase-oc.5](sase-oc.5.md) | 1 |
| [bbugyi200.athena.sase-oc.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oc.6/README.md) | [sase-oc.6](sase-oc.6.md) | 1 |
| [bbugyi200.athena.sase-oc.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oc.7/README.md) | [sase-oc.7](sase-oc.7.md) | 1 |
| [bbugyi200.athena.sase-oc.8](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-oc.8.md) | [sase-oc.8](sase-oc.8.md) | 1 |
| [bbugyi200.athena.sase-oc.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oc.land/README.md) | [sase-oc](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`48856bc`](https://github.com/sase-org/sase/commit/48856bc891f0a3f30dc5e3805c53f6bd2c840c18) | feat(completion): add the CompletionSpec model and argparse tree walker | [sase-oc.1](sase-oc.1.md) | 2026-08-17 10:03:17 EDT |
| sase | [`1482fc1`](https://github.com/sase-org/sase/commit/1482fc1dc573af7f34dfb872110d822ee3b72eb0) | feat(completion): add native zsh emitter and sase completion CLI | [sase-oc.2](sase-oc.2.md) | 2026-08-17 10:53:53 EDT |
| sase | [`c3da174`](https://github.com/sase-org/sase/commit/c3da174ea12448497bafe9ace114e4bcd7e6c513) | feat(completion): emit bash and fish scripts from the shared spec | [sase-oc.3](sase-oc.3.md) | 2026-08-17 11:32:38 EDT |
| sase | [`24d892b`](https://github.com/sase-org/sase/commit/24d892b4de80ef1cc77849217352d91dbbcdfc39) | feat(completion): add pre-argparse candidates fast path | [sase-oc.4](sase-oc.4.md) | 2026-08-17 11:59:30 EDT |
| sase | [`3e9be9c`](https://github.com/sase-org/sase/commit/3e9be9ce44876f800bc21cc1b86e787c6be58132) | feat(completion): install scripts, doctor checks, and update refresh | [sase-oc.7](sase-oc.7.md) | 2026-08-17 12:26:21 EDT |
| sase | [`aca2b7a`](https://github.com/sase-org/sase/commit/aca2b7ac6a4a577bdca921c9add5ea5214a15112) | feat(completion): add remaining value-kind providers | [sase-oc.5](sase-oc.5.md) | 2026-08-17 12:51:24 EDT |
| sase | [`c0dd172`](https://github.com/sase-org/sase/commit/c0dd17213c17db643240e4e92d91b61b4c11a724) | feat(completion): wire dynamic value candidates into zsh/bash/fish | [sase-oc.6](sase-oc.6.md) | 2026-08-17 14:53:12 EDT |
| sase | [`017b488`](https://github.com/sase-org/sase/commit/017b488e6471eee0f8bea2acde8af686d567b087) | docs(completion): document shell completion end to end and close polish items | [sase-oc.8](sase-oc.8.md) | 2026-08-17 15:38:54 EDT |
| sase | [`2318047`](https://github.com/sase-org/sase/commit/23180476f1172081a947de96e76947767780755c) | feat(completion): complete glossary terms and harden install target choice | [sase-oc](README.md) | 2026-08-17 16:33:48 EDT |
