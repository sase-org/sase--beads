# Bead: sase-1i5.9.1 — Publish sase-core and sase, then raise plugin floors

[Bead Pages](../README.md) / [sase-1i5.9](sase-1i5.9.md) / sase-1i5.9.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1i5.9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1i5.9.md) · **Assignee:** `sase-1i5.9.1.land`
**Created:** 2026-10-08 14:37:02 EDT
**Plan:** [202610/release\_sase\_core\_and\_plugin\_floors.md](https://github.com/sase-org/sase--plans/blob/main/202610/release_sase_core_and_plugin_floors.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/release_sase_core_and_plugin_floors.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/release_sase_core_and_plugin_floors.md

<!-- sase:links:end -->

## Description

A complete sase-core-rs release whose tag contains the commit in sase sase-core-revision.txt is on PyPI, sase master Master Gate is green and Full CI is fresh-green, ci_watch publishes sase against that floor, plugin floors that do not resolve are raised and published, and sase-10d plus phase bead sase-1i5.9 are closed done. Parent epic sase-1i5 stays open for its land agent.

## Notes

[2026-10-19T12:38:32Z · sase-1mk.9.7.land] RELEASE EVIDENCE ONLY (2026-10-19): sase v0.18.0 and core v0.42.1 are published and install together; Publish 39242329155, Full CI 39229885153, Master Gate 39237716543, and core macOS job 117901404963 passed. Preserve this phase as in progress for its remaining plugin-floor work and parent-epic ownership. Evidence: file:explicit:588c932adae1aadce88ef449.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1i5.9.1.1--1][1] | epic decisions and plan | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1i5.9.1.1.md

<!-- sase:referenced-by:end -->
