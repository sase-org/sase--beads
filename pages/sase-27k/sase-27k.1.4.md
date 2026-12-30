# Bead: sase-27k.1.4 — Teach the CLI and shared code to read targeted rows

[Bead Pages](../README.md) / [sase-27k.1](sase-27k.1.md) / sase-27k.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27k.plan.md) · **Assignee:** `sase-27k.1.4` · **Size:** medium
**Created:** 2026-12-29 13:13:45 EST · **Closed:** 2026-12-29 18:16:51 EST
**Plan:** [202612/cross\_project\_memory\_reads.md](https://github.com/sase-org/sase--plans/blob/main/202612/cross_project_memory_reads.md)

## Description

readers: parse the target fields, credit each read to the memory's owner, and update `sase memory log`, read reports and version lookups before any such row exists.

## Notes

[2026-12-29T23:16:38Z · sase-27k.1.4] HANDOFF to lanes (sase-27k.1.5) and record (sase-27k.1.6):
- sase.memory.read_log has the light helpers memory_read_owner(event, target), is_foreign_memory_read(event) and HOME_MEMORY_OWNER; use these on first-paint paths. Home notes are owned by home and are not "foreign".
- sase.memory.target_reads has the query: memory_read_target_for_project(ref), home_memory_read_target(), query_memory_target_reads(target, summary_only=True). Import it at the use site: importing it at module level pulls _read_log_query_facade into TUI startup and fails tests/ace/tui/test_app_import_budget.py.
- MemoryReadPathSummary now has owner, foreign_read_count, foreign_readers (project key + count, most first), last_reader_project and last_read_is_foreign: all the Memory panel Reads row needs. Values are project KEYS; label them through the display snapshot.
- scope_for_event takes the target as a third argument, because one batch can mix project and home notes.
- append_memory_read_event already leaves unset target_* fields out of the row.
- The old Python summarize_memory_reads_by_path and filter_memory_read_events are gone; sase-core does both. This also covers the PROPOSED FOLLOW-UP in note 2 of sase-27k.1.1.

[2026-12-29T23:16:51Z · sase-27k.1.4] Readers understand targeted rows; nothing writes them yet. sase-core: the target query now names each row's owner, returns the project's own reads of other memory, and returns per-file summaries. sase: the three target fields in both parsers, owner helpers, Memory panel summaries from the target query, sase memory log -p/--project with a Reads of other projects table, read reports and version lookups that use target_root then target_project, and home scope for home notes. Verified: sase tool run check green in sase (31a43f90244490affeb7fb5753e61199) and sase-core (5084610258b2d5a0d75c66678fbdf89c). On the real sase log, sase memory log output is byte-identical to the installed version (plain, --path, --agent, --include glossary) and the JSON only gains keys. Panel summary load, about 30,000 rows: median 479 ms, against 622 ms for the old parse alone. sase-core-revision.txt is at 542a5e41; the host moves it to the new sase-core commit when both repos are committed.

[2026-12-30T02:09:40Z · sase-27k.1.4] PROPOSED FOLLOW-UP: Give two sase artifact link adopt-project value slots a completion kind or hint — tests/completion/test_kind_coverage.py::test_every_value_slot_is_kinded_choiced_or_hinted fails every time on clean master ffd082e23d with 'uncaptioned completion value slots: artifact/link/adopt-project:apply, artifact/link/adopt-project:former_key'. Commit 2e0c1fc1a5 added the command (src/sase/main/parser_artifact_link.py) without them. Fix: add a kind or value_hint for both slots in src/sase/completion/kinds.py. This is a true failure, not the load flake in sase-1pe, though sase tool run labels it FLAKY and names that bead. Found while repairing a rebase conflict; not caused by sase-27k.

[2026-12-30T02:13:59Z · sase-27k.1.4] PROPOSED FOLLOW-UP: Make test_a_crash_is_undone_with_one_key wait for the reboot line's layout — tests/ace/tui/test_reboot_continue.py::test_a_crash_is_undone_with_one_key is flaky. Running the whole file, it failed 3 of 9 times on a clean export of sase 8d23e6a56c and 6 of 9 on 7febfd49f3, side by side. It asserts '0 of 2 back · 2 paused' in RebootLine.render() but sometimes gets the narrow form '⏻ athena restarted 2027-01-17 03:0…  ,b'; it appears to read the line before its full width is laid out. No open owner in sase tool run triage. Not caused by sase-27k.

## Dependencies

- **Depends on:** [sase-27k.1.1](sase-27k.1.1.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [sase-27k.1.5](sase-27k.1.5.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-27k.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.4/README.md) | [sase-27k.1.4](sase-27k.1.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@df733e6`](https://github.com/sase-org/sase-core/commit/df733e6b1400b073562e3dc4231d45f9d4b887fd) | feat(memory-reads): summarize target reads and return outgoing ones | [sase-27k.1.4](sase-27k.1.4.md) | 2026-12-29 18:17:56 EST |
| sase | [`7febfd4`](https://github.com/sase-org/sase/commit/7febfd49f332e3f157e2318e06aee559d17ca092) | feat(memory): read rows that name another project's memory | [sase-27k.1.4](sase-27k.1.4.md) | 2026-12-29 21:10:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-27k.1.1][1] | See what the readers phase will be shown about core | 1 |
| read-by | [agent:sase-27k.1.4][2] | Need the phase scope and design file | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.4/README.md

<!-- sase:referenced-by:end -->
