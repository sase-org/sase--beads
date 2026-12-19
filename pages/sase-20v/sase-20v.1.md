# Bead: sase-20v.1 — Mirror Bob task notes and images into SASE beads

[Bead Pages](../README.md) / [sase-20v](README.md) / sase-20v.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-20v](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20v.md) · **Assignee:** `sase-20v.1.land`
**Created:** 2026-12-19 08:37:44 EST
**Plan:** [202612/bob\_bead\_notes.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_bead_notes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_bead_notes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_bead_notes.md

<!-- sase:links:end -->

## Description

Each new Bob bead preserves every task note and gives readers access to its images at the bead repository's visibility.

## Notes

[2026-12-19T17:35:15Z · sase-20w.land] DISCOVERED ISSUE: Proposed by sase-20w.3 (note #2, ToolRun 39b9ceae2e078b4c7d82270dc56fba33): sase-bob tests/test_sase_api.py::test_a_draft_with_attachments_creates_one_note_with_manifest (added by sase-20v.1.5 commit c315f98) fails against current sase-core because created.initial_note strips trailing newline ('...image-1.png' != '...image-1.png\n'); also src/bob_sase/store.py from c315f98 is at 63% branch coverage.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-20v.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.land/README.md) | [sase-20v.1](sase-20v.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-20v.1.2][1] | Need parent epic scope | 2 |
| read-by | [agent:sase-20v.1.3][2] | Check parent epic notes and context | 1 |
| read-by | [agent:sase-20v.1.4][3] | Need parent epic scope, phases, and remaining work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.4/README.md

<!-- sase:referenced-by:end -->
