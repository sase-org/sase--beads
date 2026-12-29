# Bead: sase-27g — Dev version label stays on v0.19.0 because frozen release tags are never on master

[Bead Pages](../README.md) / sase-27g

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27f](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27f/README.md) · **Size:** small
**Created:** 2026-12-29 10:51:06 EST · **Closed:** 2026-12-29 15:51:50 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-274][1] | The next frozen release will show the same stale label unless this lands first |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-274/README.md

<!-- sase:links:end -->

## Description

Root cause: `probe_git_metadata_at_ref` (src/sase/version/_git.py) picks the release with `git describe --tags --match 'v[0-9]*' --abbrev=0 <ref>`, which only sees tags that are ancestors of the ref. Frozen-commit releases (decisions:frozen-commit-releases) put the tag on a `release/vX.Y.Z` branch that is never merged, so master can never see it. `derive_display_version` (src/sase/version/_display.py) then ignores the declared version whenever any tag was found.

Result on 6806c5d59e: pyproject.toml and `sase.__version__` say 0.20.0, but the label is `0.19.0+1061.g6806c5d59`. v0.19.0 is an abandoned release that never reached PyPI. The label will stay on v0.19.0 after every later frozen release.

Suggested fix, in `probe_git_metadata_at_ref`:

1. Read the version declared at `<ref>` itself (`git show <ref>:pyproject.toml`). Do not use the working tree's version: the "latest" label is computed for the upstream ref, which can declare a newer version.
2. If tag `v<declared>` exists and is newer than the tag `git describe` found, use it.
3. Otherwise keep today's result. That covers ordinary merged tags, repos with no root pyproject.toml, and clones without the tag.

The existing `git rev-list --count <tag>..<ref>` then needs no change: `v0.20.0..6806c5d59e` is 70, so the label becomes `0.20.0+70.g6806c5d59`.

Do not pick "the highest tag in the repo" instead: an old checkout would claim the newest release. Do not merge the tag into master: the runbook forbids it because it drops commits from the next release notes.

Done when a test with a real temporary git repo (tag on an unmerged branch, version bump copied to master) gets the declared release, tests for ordinary tags and untagged repos still pass, and `sase version -j` on master shows 0.20.0 or newer.

---

\## Bug

- **Location:** `src/sase/version/_git.py:probe_git_metadata_at_ref`

On master at 6806c5d59e or later, with tags fetched: `git describe --tags --match 'v[0-9]*' HEAD` prints v0.19.0-1061-g6806c5d59e, and `git merge-base --is-ancestor v0.20.0 HEAD` fails. In a dev install, `sase version -j` shows source_version 0.20.0 but display_version 0.19.0+1061.g6806c5d59, and the TUI title shows the latter.


Every dev install shows a release that never shipped in the TUI title, `sase version`, `sase doctor` and the update screens. The mode-switch preview compares the same label, so going from dev to 0.20.0 is not marked "down" even though it drops newer commits. Update detection for dev installs uses git ahead/behind and is not affected.

## Lineage

```mermaid
flowchart TD
    n0["sase-27g: Dev version label stays on v0.19.0 because frozen release tags are never on master [closed]"]
```

## Runs

- [sase-27h](../sase-27h/README.md) ✓ done · 2026-12-29

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-27f][1] | Check the filed bead and which links were recorded | 2 |
| read-by | [agent:sase-27n][2] | Context for the release failure sase-27h fixes | 1 |
| read-by | [agent:sase-27n--gem][3] | Verify context bead behind sase-27h | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27f/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27n/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27n.md

<!-- sase:referenced-by:end -->
