# Bead: sase-y6 — Notification +1 corroboration and ci\_watch incident-combination dedup

[Bead Pages](../README.md) / sase-y6

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.05k](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.05k.md) · **Assignee:** `sase-y6.land`
**Created:** 2026-09-07 17:06:55 EDT · **Closed:** 2026-09-08 10:32:12 EDT
**Plan:** [202609/ci\_watch\_notification\_plus\_one.md](https://github.com/sase-org/sase--plans/blob/main/202609/ci_watch_notification_plus_one.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/ci_watch_notification_plus_one.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/ci_watch_notification_plus_one.md

<!-- sase:links:end -->

## Description

A repeated CI failure adds a quiet, visible +1 note to its existing notification instead of a new notification; a new notification arrives only when a repo that no existing CI-failure notification covers starts failing.

## Notes

[2026-09-08T12:48:23Z · sase-y3.land--1] DISCOVERED ISSUE (found by the sase-y3 land agent during its just check-full landing gate): phase sase-y6.5's commit 9abf4724c 'feat(notifications): add +1 badge CLI and split notification store into facade/wire/catalog layers' added CLI surface without regenerating the checked-in completion snapshot, so master is red on two nodes.

FAILING NODES: tests/completion/test_snapshot.py::test_checked_in_snapshot_has_no_drift and ::test_current_structural_view_matches_checked_in_snapshot. Reproduced deterministically in isolation (.venv/bin/python -m pytest tests/completion/test_snapshot.py -q), not only under the full parallel lane. Observed at HEAD 63f385c9a on 2026-09-08.

EVIDENCE: diffed current_structural_view() against tests/completion/snapshots/cli_spec.json; the entire delta (155 diff lines, nothing else) is confined to .root.subcommands[notify]: a new '+1' subcommand subtree (positionals id/note, options -k/--dedup-key, -s/--sender) plus three new 'notify create' options (-k/--dedup-key, -p/--plus-one-note, -S/--supersedes) and its changed description_digest. git log -S'Append a +1 corroboration note' -- src/sase/main/parser_commands.py names 9abf4724c as the sole introducing commit, and that commit's stat touches parser_commands.py but not cli_spec.json.

NOT CAUSED BY sase-y3: the sase-y3 land tree's diff (src/sase/sdd/_artifact_link_machine_store.py, sdd/artifact_link_store.py, workspace_provider/_ownership_authorize.py, workspace_provider/_ownership_types.py, agents_sync/referenced_by_publication.py, scripts/sase_chop_artifact_link_backfill.py) contains no argparse or completion-snapshot change.

FIX: just sync-completion-spec (tools/sync_completion_spec --write), committed with the sase-y6 landing. Worth also checking any test that hardcodes the notify subcommand list, as the analogous artifact-link drift instance recorded on sase-pr broke a second alphabetical-options test alongside the snapshot nodes; the check-full run reported only these two failures.

CLASS CONTEXT: same recurring mechanism documented on task sase-pr (closed superseded 2026-09-06, evidence attribution transferred to sase-o0) - a commit adds argparse surface without regenerating cli_spec.json. Routed here as the causing epic rather than as a new task or a +1 on that superseded bead.

[2026-09-08T14:32:12Z · sase-y6.land--1] Verified all five phases complete against source and commits (details in the sase-y6.land family transcript); end-to-end smoke of the +1 badge / ci_watch dedup feature passed; integration review of post-epic commits found nothing to update; epic-symbols list was empty. All three PROPOSED FOLLOW-UPs dispositioned: y6.2#1 sase-xp flag gate moot (bead closed, gate passes); y6.2#2 sdd markdown fmt moot (fmt-md-check passes); y6.3#1 missing y6.2 CLI work re-landed in-epic by commit 9abf4724c under sase-y6.5. Landing gate: just check-full (monitor gjydvdfzbtz0) ran 39601 passed / 3 failed. Two failures were this epic's own completion-spec drift (notify +1 subcommand and notify create -k/-p/-S options never synced) — fixed via just sync-completion-spec, completion suite green. Third, test_grok_usage_probe_reaps_descendant_processes, is a flake caused by sase-y5.6 (fails-then-passes on an unchanged tree) — recorded as DISCOVERED ISSUE on sase-y5, no task bead per policy. Landing also carries two repairs noted on sase-y5: Justfile epic-symbol sase-y5.7(SyntheticUsageProvider) re-keyed to open bead sase-y5.11, and the duplicate flake-baseline fixed-at line for test_ace_and_lsp_directive_name_rows_match removed (sase-xe 00:40:36Z instant is a strict superset).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-y6.1](sase-y6.1.md) | Rust notification store +1 model and upsert | ✓ closed | medium | 2026-09-07 | 1 | 1 |
| [sase-y6.2](sase-y6.2.md) | sase notify +1 and create upsert | ✓ closed | medium | 2026-09-07 | 0 | 0 |
| [sase-y6.3](sase-y6.3.md) | Notification panel +1 badges and iteration | ✓ closed | medium | 2026-09-07 | 1 | 1 |
| [sase-y6.4](sase-y6.4.md) | ci\_watch incident-combination notifications | ✓ closed | medium | 2026-09-07 | 0 | 0 |
| [sase-y6.5](sase-y6.5.md) | Integrated verification and config alignment | ✓ closed | small | 2026-09-07 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-y6: Notification +1 corroboration and ci_watch incident-combination dedup [closed]"]
    n1["sase-y6.1: Rust notification store +1 model and upsert [closed]"]
    n2["sase-y6.2: sase notify +1 and create upsert [closed]"]
    n3["sase-y6.3: Notification panel +1 badges and iteration [closed]"]
    n4["sase-y6.4: ci_watch incident-combination notifications [closed]"]
    n5["sase-y6.5: Integrated verification and config alignment [closed]"]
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
| [bbugyi200.athena.sase-y6.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-y6.1/README.md) | [sase-y6.1](sase-y6.1.md) | 1 |
| [bbugyi200.athena.sase-y6.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-y6.3/README.md) | [sase-y6.3](sase-y6.3.md) | 1 |
| [bbugyi200.athena.sase-y6.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-y6.5/README.md) | [sase-y6.5](sase-y6.5.md) | 1 |
| [bbugyi200.athena.sase-y6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-y6.land.md) | [sase-y6](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@a86bb91`](https://github.com/sase-org/sase-core/commit/a86bb91bf4978925d98b877688af3298fe408d96) | feat(notifications): add plus-one entries, dedup key, and create-or-plus-one upsert | [sase-y6.1](sase-y6.1.md) | 2026-09-07 17:39:43 EDT |
| sase | [`5665525`](https://github.com/sase-org/sase/commit/5665525e7f27d90cf2898ca75de9982537267c4d) | feat(notifications): render +1 badges and iterate evidence in the ACE panel | [sase-y6.3](sase-y6.3.md) | 2026-09-08 06:26:37 EDT |
| sase | [`9abf472`](https://github.com/sase-org/sase/commit/9abf4724ce37b0a3e580c628f4fd9fbf5e9a1b57) | feat(notifications): add +1 badge CLI and split notification store into facade/wire/catalog layers | [sase-y6.5](sase-y6.5.md) | 2026-09-08 06:55:08 EDT |
| sase | [`7b93472`](https://github.com/sase-org/sase/commit/7b934722f87355adbe97e4ea22da5ffb353be847) | fix(verify): sync the notify +1 completion spec, re-key the sase-y5.7 epic symbol, and dedupe the flake baseline | [sase-y6](README.md) | 2026-09-08 11:56:17 EDT |
