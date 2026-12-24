# Bead: sase-24k.1.2 — Bob reports link labels and reads archived tasks

[Bead Pages](../README.md) / [sase-24k.1](sase-24k.1.md) / sase-24k.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-24k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-24k.plan.md) · **Assignee:** `sase-24k.1.2` · **Size:** medium
**Created:** 2026-12-24 10:22:04 EST · **Closed:** 2026-12-24 11:17:34 EST
**Plan:** [202612/bob\_task\_link\_mirroring.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_link_mirroring.md)

## Description

bob-json: in bob-cli, add each link's label, sentence, and mention marker to the request JSON, and read and link archived tasks without making them writable.

## Notes

[2026-12-24T16:17:22Z · sase-24k.1.2] PROPOSED FOLLOW-UP: late-links cannot rely on every agent note's task field being current — the plan says Bob keeps it up to date after archiving, but on the real vault 15 of the 117 agent notes still name the live note while the task (same block ID) sits in that note's done/<stem>_done.md. Most reached their state on 2026-12-15 to 12-17, the newest on 12-21. Because a live note always wins, bob agents requests -t answers task_not_found for them, before and after this change. sase-24k.1.6 should treat task_not_found on a live path as "maybe archived" and retry the same block ID as done/<parent>/<stem>_done.md, or bob-cli should repair the stale fields.

[2026-12-24T16:17:34Z · sase-24k.1.2] bob-cli: relation targets in bob agents requests JSON now carry label, label_description, and mention; link targets and requests -t also resolve into done/ (archived: true, never eligible) when no live note matches. Verified: sase tool run check (703d70ec47424a179d005b21bd98e050) green on current origin/master, 6859 tests passed, 0 failed; 13 new tests in linked_tests.rs cover labels both ways, a label without a sentence, a mention, a malformed line, archived reads by path and by name, links into the archive, twin block IDs, one archive listing per command, unchanged digests, and anchor/bind/claim/refuse/file reads refusing an archived task. docs-check green. Read-only comparison with the installed bob on the real vault: 27 archived tasks now readable, no digest changed in the sampled live tasks. Limits: no label in the vault has a sentence yet, so label_description was seen only in tests; -a/-i file reads and -n/-l stay live-only. See the PROPOSED FOLLOW-UP note on stale agent-note task fields for sase-24k.1.6.

[2026-12-24T16:17:51Z · sase-24k.1.2] Correction to the close note: linked_tests.rs has 11 new tests, not 13. Everything else in that note stands.

## Dependencies

- **Blocks:** [sase-24k.1.4](sase-24k.1.4.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [sase-24k.1.6](sase-24k.1.6.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-24k.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.2/README.md) | [sase-24k.1.2](sase-24k.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24k.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-24k.1.3][2] | Bob JSON phase: which fields landed | 1 |
| read-by | [agent:sase-24k.1.4][3] | Dependency phase: Bob label reports | 1 |
| read-by | [agent:sase-24k.1.5][4] | Need prior phase outcome for snapshots phase | 1 |
| read-by | [agent:sase-24k.1.6][5] | Prior phase outcome for late-links phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.6/README.md

<!-- sase:referenced-by:end -->
