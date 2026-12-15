# Bead: sase-z8 — Keep shell completion current with the installed SASE CLI

[Bead Pages](../README.md) / sase-z8

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0i9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0i9.md) · **Assignee:** `sase-z8.land`
**Created:** 2026-09-10 09:46:03 EDT · **Closed:** 2026-09-18 06:03:02 EDT
**Plan:** [202609/completion\_freshness.md](https://github.com/sase-org/sase--plans/blob/main/202609/completion_freshness.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/completion_freshness.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/completion_freshness.md

<!-- sase:links:end -->

## Description

Restore usage completion and reliably refresh and verify generated shell scripts when commands change, including on chezmoi-managed machines.

## Notes

[2026-09-10T21:59:09Z · 0ix.f0--4] DISCOVERED ISSUE: tests/completion/test_snapshot.py::test_checked_in_snapshot_has_no_drift and ::test_current_structural_view_matches_checked_in_snapshot fail on current master, reproduced 2026-09-10 in workspace sase_21 while verifying an unrelated usage-limit provider diff (no completion/CLI-surface files touched; git stash -u confirms the diff removed does not change the outcome). Both assert the checked-in cli_spec.json structural snapshot has no drift against the live argparse tree.

A closed sibling report (sase-pr, superseded by sase-o0) documented the same node pair's general failure mechanism: the snapshot goes stale whenever CLI/argparse surface changes without a same-commit 'just sync-completion-spec' run. Given this epic (sase-z8, phases .2/.3 in progress) is actively restructuring shell-completion installation, that mechanism plausibly explains this instance too — routing here per this epic's explicit scope (flag sase-z9, completion_managed_install_recipe, created by phase .2) rather than filing a new CI task bead or reopening sase-pr.

[2026-09-11T15:14:38Z · sase-yy.8.6.land--2] DISCOVERED ISSUE CORROBORATION during sase-yy.8.6 follow-up triage: configured bead-aware flag lint on primary 2b811499c now errors, rather than merely warning, for live sase-z9/completion_managed_install_recipe with no registry definition. The checker names creator sase-z8.2; that phase is still in_progress. Evidence file:explicit:acf16e3383aad64aaf3f2f99. Child .6 also forwarded completion/help snapshot drift, which overlaps your existing note #1; that portion is forwarded historical evidence, not a fresh snapshot-test run. No new task or live flag mutation.

[2026-09-11T15:48:16Z · 0ji] DISCOVERED ISSUE CORROBORATION: During usage_group_refinement verification on 2026-09-11 at primary 64360feed with the current usage-indicator/config/docs/snapshot implementation in the worktree, just check passed fmt python, fmt markdown, keep-sorted, ruff, and mypy, then failed lint (feature flags) rule 8 for live sase-z9/completion_managed_install_recipe with no registry definition. The same run also named sase-z6/ace_unified_agents, routed separately to sase-xe.16.11.7.14.6.7. No new task or live flag mutation.

[2026-09-18T06:46:10Z · sase-123.7.6.5.land] DISCOVERED ISSUE CORROBORATION from proposed follow-up on phase sase-123.7.6.3: reproduced on clean current HEAD 99eb1acc0e with 'just test tests/completion/test_snapshot.py -q' (2 failed, 2 passed). src/sase/main/parser_gate.py gate cancel accepts optional gate_ref plus -i/--id and -k/--kind, while tests/completion/snapshots/cli_spec.json omits both options and records gate_ref nargs as null instead of '?'. This is the same checked-in argparse/completion snapshot drift already recorded in sase-z8 note 1 and belongs to its completion-freshness/acceptance scope; no task bead created. Closed umbrella sase-pr was reviewed but explicitly retired/superseded and forbids further +1s.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-z8.1](sase-z8.1.md) | Detect stale scripts and make local installation and refresh reliable | ✓ closed | medium | 2026-09-10 | 1 | 1 |
| [sase-z8.2](sase-z8.2.md) | Replace frozen chezmoi snapshots with a repeatable installation recipe | ✓ closed | medium | 2026-09-10 | 1 | 0 |
| [sase-z8.3](sase-z8.3.md) | Verify shell behavior, migration, and documentation end to end | ✓ closed | medium | 2026-09-10 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-z8: Keep shell completion current with the installed SASE CLI [closed]"]
    n1["sase-z8.1: Detect stale scripts and make local installation and refresh reliable [closed]"]
    n2["sase-z8.2: Replace frozen chezmoi snapshots with a repeatable installation recipe [closed]"]
    n3["sase-z8.3: Verify shell behavior, migration, and documentation end to end [closed]"]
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
| [bbugyi200.athena.sase-z8.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-z8.1/README.md) | [sase-z8.1](sase-z8.1.md) | 1 |
| [bbugyi200.athena.sase-z8.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-z8.2/README.md) | [sase-z8.2](sase-z8.2.md) | 0 |
| [bbugyi200.athena.sase-z8.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-z8.3/README.md) | [sase-z8.3](sase-z8.3.md) | 0 |
| [bbugyi200.athena.sase-z8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-z8.land/README.md) | [sase-z8](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`25266f2`](https://github.com/sase-org/sase/commit/25266f215dd16b12da78f0aed9cf2a02b3c245c0) | feat(completion): refresh stale shell scripts reliably | [sase-z8.1](sase-z8.1.md) | 2026-09-10 10:29:48 EDT |
