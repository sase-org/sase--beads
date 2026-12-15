# Bead: sase-jg — Remove stale symvision --epic-symbol exemption for closed bead sase-j3 (SnippetTriggerMatch)

[Bead Pages](../README.md) / sase-jg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.xq](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.xq.md) · **Size:** xsmall
**Created:** 2026-08-10 19:51:26 EDT · **Closed:** 2026-08-12 08:00:49 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-nm][1] | same stale Symvision --epic-symbol exemption pattern for a closed bead, but for sase-j3(SnippetTriggerMatch); useful precedent, not a duplicate of the current sase-n9 symbols. |
| related | [bead:sase-o7][2] | the six earlier instances, all closed. Read a couple before designing the fix: they show the entries are always removed correctly once someone looks, so the defect is purely one of WHEN the cleanup happens, not of how hard it is. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nm/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o7/README.md

<!-- sase:links:end -->

## Description

just lint fails at the _lint-symvision recipe on current master (verified via git stash on a clean tree -- identical failure, so this predates and is unrelated to my in-progress work): 'Error: --epic-symbol sase-j3(SnippetTriggerMatch): bead sase-j3 is closed. Remove this stale --epic-symbol entry and clean up the symbol.' Justfile:306 still passes --epic-symbol "sase-j3(SnippetTriggerMatch)" to the symvision invocation for closed bead sase-j3. Fix: remove that --epic-symbol entry from the Justfile and either delete the now-dead SnippetTriggerMatch symbol or otherwise resolve why symvision still flags it as unused/private-misused, per sase/memory/symvision.md's epic-whitelist guidance. This is the same recurring pattern as prior beads sase-bz/sase-by/sase-bu/sase-i0 (stale epic-symbol exemptions for other closed beads), just for a different bead/symbol. Discovered while running just check/just lint for an unrelated CLI-rename plan (sase/repos/plans/202608/stitch_create_migration.md) in workspace sase_13.

## Notes

[2026-08-11T00:07:14Z · sase-j8.land] ALREADY FIXED on master: commit 9edf68079 (epic sase-j3 land agent, 2026-08-10T23:32:07Z) removed the '--epic-symbol "sase-j3(SnippetTriggerMatch)"' line from the Justfile _lint-symvision recipe and made SnippetTriggerMatch private (dropped from __all__). Verified from workspace sase_11 at HEAD 9c46891c5: 'just check' passes the 'lint (symvision)' stage clean. This bead was filed from workspace sase_13 whose HEAD was 62a4ddeb5, before the fix landed. Recommend closing as already-resolved. Reported independently as a PROPOSED FOLLOW-UP by phase bead sase-j8.4.

[2026-08-12T12:00:49Z · yb] Backlog triage (2026-08-12): verified at HEAD 62951abcb. Justfile:306-311 now carries only sase-js(...) epic-symbol entries; the sase-j3(SnippetTriggerMatch) line was removed by 9edf68079 and the remaining sweep by e1c3d477b. 'just _lint-symvision' passes clean.

## Lineage

```mermaid
flowchart TD
    n0["sase-jg: Remove stale symvision --epic-symbol exemption for closed bead sase-j3 (SnippetTriggerMatch) [closed]"]
```
