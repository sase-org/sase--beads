# Bead: sase-jh — sase stitch list lists repos, not stitches, and overlaps sase repo list

[Bead Pages](../README.md) / sase-jh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-j8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-j8.land/README.md) · **Size:** large
**Created:** 2026-08-10 20:05:42 EDT · **Closed:** 2026-08-12 08:01:25 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j8][1] | the epic that renamed `sase vcs` to `sase stitch` and deliberately deferred this relocation; its plan sase/repos/plans/202608/stitch_rename.md documents the wart under 'Known design wart to flag, not fix'. |
| related | [bead:sase-je][2] | proposes fixing ace/restore.py's `sase stitch create` invocation; both touch the `sase stitch` subcommand surface, so the two fixes could collide in src/sase/main/parser_stitch.py and docs/vcs.md. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j8/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-je/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-j8.1 (epic sase-j8, epic plan sase/repos/plans/202608/stitch_rename.md documents it under 'Known design wart to flag, not fix').

After epic sase-j8 renamed the `sase vcs` command tree to `sase stitch` (commit 83e3d3c27), `sase stitch list` renders the repository *constellation* — primary, linked, and sidecar repos with branch, dirty state, commit counts, and activity — not stitches. Reproduce with `sase stitch --help` and `sase stitch list`; the help text itself reads 'Inspect the repository constellation ... or show their cross-repository stitch timeline.'

Two consequences:
1. The subcommand name is now misleading: 'list' under 'stitch' lists repos.
2. It overlaps the already-existing `sase repo list`, which also enumerates the project's primary, sidecar, linked, and external repos.
3. Bare `sase stitch` still defaults to `sase stitch list` through the central `_default_list_subcommands()` convention (src/sase/main/parser.py), so the bare command shows repos rather than the stitch timeline that the Stitch name implies.

Proposed remediation (needs a design decision, hence the size): move repo-constellation listing under `sase repo` — either by folding its columns into `sase repo list` or by adding a distinct `sase repo stats`-style subcommand — and repoint bare `sase stitch` at `sase stitch log` (the commit/stitch timeline). Keep `sase stitch list` and `sase vcs list` accepted as deprecated aliases so existing invocations and agent muscle memory keep working, following the alias precedent already established by sase-j8.1 (parser_stitch.py's aliases=['vcs'], the parser_vcs.py/vcs_handler.py facade shims, and _COMMAND_REGISTRARS carrying both keys).

Relevant code: src/sase/main/parser_stitch.py, src/sase/main/stitch_handler.py, src/sase/main/parser.py (_COMMAND_REGISTRARS, _COMPACT_ROOT_COMMANDS, _default_list_subcommands), src/sase/vcs_list/ (the engine, deliberately not renamed), src/sase/main/parser_repo.py, docs/vcs.md, docs/cli.md.

Note the concurrent tale sase/repos/plans/202608/stitch_create_migration.md is adding `sase stitch create`; whoever works this should land after or coordinate with it, since both reshape the `sase stitch` subcommand set.

## Notes

[2026-08-11T00:06:19Z · sase-j8.land] RELATED: sase-je — proposes fixing ace/restore.py's `sase stitch create` invocation; both touch the `sase stitch` subcommand surface, so the two fixes could collide in src/sase/main/parser_stitch.py and docs/vcs.md.

[2026-08-11T00:06:31Z · sase-j8.land] RELATED: sase-j8 — the epic that renamed `sase vcs` to `sase stitch` and deliberately deferred this relocation; its plan sase/repos/plans/202608/stitch_rename.md documents the wart under 'Known design wart to flag, not fix'.

[2026-08-12T12:01:25Z · yb] Backlog triage (2026-08-12): verified at HEAD 62951abcb. Commit 3306e093c ('feat(cli)!: rename stitch log to list') moved the stitch timeline to 'sase stitch list', pointed bare 'sase stitch' and the legacy 'sase vcs' alias at the timeline, and deleted the old repository-summary implementation plus its unused repo-stats provider/core stack. Both consequences this bead named (list-under-stitch lists repos; overlap with 'sase repo list') are gone.

[2026-08-25T21:59:02Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-je

[2026-08-25T21:59:04Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j8

## Lineage

```mermaid
flowchart TD
    n0["sase-jh: sase stitch list lists repos, not stitches, and overlaps sase repo list [closed]"]
```
