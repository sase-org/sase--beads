# Bead: sase-2ax.1.1 — Room in the bead store for causes and reviewed verdicts

[Bead Pages](../README.md) / [sase-2ax.1](sase-2ax.1.md) / sase-2ax.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2ax.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2ax.plan.md) · **Assignee:** `sase-2ax.1.1` · **Size:** medium
**Created:** 2027-01-01 15:06:19 EST · **Closed:** 2027-01-01 16:18:35 EST
**Plan:** [202701/standing\_run\_log.md](https://github.com/sase-org/sase--plans/blob/main/202701/standing_run_log.md)

## Description

core-record: in sase-core, add an optional cause to contributions, store a reviewed run's verdict in its bead's type fields, call a run fixed whenever its items are gone, and return when each set-aside ends.

## Notes

[2027-01-01T21:18:27Z · sase-2ax.1.1] Old-reader proof, with released sase-core-rs 0.47.4 (the version in sase's pyproject.toml) on a store that holds a contribution cause of an unknown kind and a reviewed verdict:
- Reads: show, list, runs and history all work. The old core ignores the cause and sees the four run_* type fields.
- Writes: the old core then added a note, changed another type field and saved a second contribution. The new core still reads the cause and the verdict afterwards.
- Limit: when the old core itself merges a diverged event stream (bead_merge_event_streams), it rewrites the events without the cause. Nothing else is lost. Machines that merge bead stores should run the new core before causes matter there.

API for the next phases:
- Contribution request and wire: optional cause {kind, text?}. kind must be a snake_case slug on write.
- bead_store_reviewed_verdict(beads_dir, bead_id, {verdict, items, missed_items, closed_at, recorded_by?, now?}, origin="host"). A missed run must name its missed items. A different verdict on the same close is a conflict.
- bead_reviewed_verdict(task_type_fields, closed_at) returns {verdict, items, missed_items} or None. Rust: IssueWire::reviewed_verdict().
- decide_standing_start also returns set_aside_until, a map from item to its UTC end time. set_aside is unchanged.

[2027-01-01T21:18:35Z · sase-2ax.1.1] Implemented in sase-core: contribution causes, host-only reviewed verdicts, fixed-means-gone, and set-aside end times. sase tool run check passed in sase-core (run bc5e76802e6657e61234c207cc92435b), sase's 133 standing and contribution tests passed against the new core, and sase-core-rs 0.47.4 reads and writes a store with both additions (see the note).

## Dependencies

- **Blocks:** [sase-2ax.1.2](sase-2ax.1.2.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [sase-2ax.1.4](sase-2ax.1.4.md) ✓ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-2ax.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.1/README.md) | [sase-2ax.1.1](sase-2ax.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@63aa51d`](https://github.com/sase-org/sase-core/commit/63aa51d059fbc5bd966a380e6c886cdb08cd83c4) | feat(bead): store causes and the verdicts of reviewed runs | [sase-2ax.1.1](sase-2ax.1.1.md) | 2027-01-01 16:19:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-2ax.1.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-2ax.1.2][2] | See what the dependency phase delivered | 1 |
| read-by | [agent:sase-2ax.1.3][3] | API notes for causes and verdicts | 1 |
| read-by | [agent:sase-2ax.1.4][4] | see what storage phase landed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.4/README.md

<!-- sase:referenced-by:end -->
