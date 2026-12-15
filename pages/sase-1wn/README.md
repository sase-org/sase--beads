# Bead: sase-1wn — macOS CI flake: albums\_sync edited-track commit sees a clean tree

[Bead Pages](../README.md) / sase-1wn

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.hs--2` · **Size:** large
**Created:** 2026-12-05 19:45:22 EST · **Closed:** 2026-12-06 11:20:42 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1wm][1] | two independent macOS flakes on bob-cli CI run 47584246809 |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wm/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/cli/albums_sync.rs::edited_track_is_preserved_and_deleting_it_allows_regeneration`
- **Repro:** `cargo test -p bob-obsidian --test cli albums_sync::edited_track_is_preserved_and_deleting_it_allows_regeneration`

`commit_all` (`git add -A` then `git commit`) after appending `Hand edit.` to the generated track panicked at `tests/cli/support.rs:872` with:

\```
status: exit status: 1
stdout:
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
\```

Observed on macOS CI job 145875588780, run https://github.com/bobs-org/bob-cli/actions/runs/47584246809 at SHA bb73311435744b653628355b48f88dbc71aebf6a (contains fixture 29654ba9). Same SHA's Ubuntu job passed this test (4664+ other CLI tests; job 145875588834 succeeded). Same node and "nothing to commit" symptom previously failed macOS release run 47546550965 (named in plan 202612/unblock_bob_cli_release_train.md). Not a meet_route regression: all 15 `meet_route` lib tests passed on this macOS job.

---

\## Flake report

- **Test:** `tests/cli/albums_sync.rs::edited_track_is_preserved_and_deleting_it_allows_regeneration`
- **Repro:** `cargo test -p bob-obsidian --test cli albums_sync::edited_track_is_preserved_and_deleting_it_allows_regeneration`

\## Flake report

- **Test:** `tests/cli/albums_sync.rs::edited_track_is_preserved_and_deleting_it_allows_regeneration`
- **Repro:** `cargo test -p bob-obsidian --test cli albums_sync::edited_track_is_preserved_and_deleting_it_allows_regeneration`

`commit_all` (`git add -A` then `git commit`) after appending `Hand edit.` to the generated track panicked at `tests/cli/support.rs:872` with:

\```
status: exit status: 1
stdout:
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
\```

Observed on macOS CI job 145875588780, run https://github.com/bobs-org/bob-cli/actions/runs/47584246809 at SHA bb73311435744b653628355b48f88dbc71aebf6a (contains fixture 29654ba9). Same SHA's Ubuntu job passed this test (4664+ other CLI tests; job 145875588834 succeeded). Same node and "nothing to commit" symptom previously failed macOS release run 47546550965 (named in plan 202612/unblock_bob_cli_release_train.md). Not a meet_route regression: all 15 `meet_route` lib tests passed on this macOS job.

## Notes

[2026-12-06T16:20:42Z · bob-cli-us.1--2] Filed in the wrong project: this is a bob-cli product bug (bobs-org/bob-cli), not a sase bug and not a flake; worked and verified under bob-cli epic phase bob-cli-us.1. Root cause: bob installs new notes via hard_link(temp,target)+unlink(temp), vault sync enabled core.fsmonitor=true on macOS, and macOS FSEvents never reports deleting a file that was once hard-linked, so Git's builtin fsmonitor marked the path clean and git status/add -A never saw the deletion (real impact: deleting a bob-created note on the Mac never synced). Traced in run 47657959537 (GIT_TRACE_FSMONITOR shows no fsevent for the unlink); plain-git repro 47659659070 missed the deletion 20/20. Fixed by f0e1dbca6 "fix(vault-sync): never enable Git fsmonitor" (vault sync never enables core.fsmonitor, converges an earlier-bob core.fsmonitor=true to false and stops the daemon; non-boolean hook paths are left alone). Proof: macOS run 47661897652 30/30 for the edited-track test and 30/30 for the new fsmonitor-reset test, vault_sync+albums_sync 75/75. Green release dry run on f0e1dbca6: https://github.com/bobs-org/bob-cli/actions/runs/47666049423. Remaining hard-link install cleanup is a PROPOSED FOLLOW-UP on bob-cli-us.1 (note #3).

## Lineage

```mermaid
flowchart TD
    n0["sase-1wn: macOS CI flake: albums_sync edited-track commit sees a clean tree [closed]"]
```
