# Bead: sase-26s.1.1 — Let an old bead cache rebuild itself

[Bead Pages](../README.md) / [sase-26s.1](sase-26s.1.md) / sase-26s.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26s.plan.md) · **Assignee:** `sase-26s.1.1` · **Size:** medium
**Created:** 2026-12-28 15:53:17 EST · **Closed:** 2026-12-28 19:00:43 EST
**Plan:** [202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

## Description

cache: make sase-core rebuild a bead cache from an older schema instead of failing on it, and move the core pin in sase.

## Notes

[2026-12-28T23:57:10Z · sase-26s.1.1] Verified: sase-core now decides on the stored schema version inside the write transaction, before any DDL, in heal_schema_in_place and invalidate_cache_in_place; an older cache gets fresh tables in place and is rebuilt on that same use. Caches with a newer schema or reducer version are left untouched. On a copy of a real version 3 store from athena (9,743 beads), the first bead_closed_ids took 1.2-1.3 s CPU and later ones 0.02 s; four processes racing with a fifth holding the file open gave one recreation, one rebuild and integrity ok. sase tool run check passed in sase-core (9cb92763) and sase (1ddc99db). An older core still running can still set a version 4 cache back to version 3 until it is updated; the new core then rebuilds it.

[2026-12-28T23:57:19Z · sase-26s.1.1] PROPOSED FOLLOW-UP: just check fails at symvision when sase-bob is not open in the workspace — the pragmas in bead_binding.py, host_completion.py and approved_launch.py are reported as 'does not reference symbol' instead of naming the missing checkout; it passed after 'sase repo open sase-bob' (runs 0e84c53e and 1ddc99db).

[2026-12-29T00:00:43Z · sase-26s.1.1] Closed by explicit `sase stitch create -B close` after create_commit landed 4689e11939 ("fix(bead): rebuild bead caches left on an older schema"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-26s.1.1` if more work remains.

## Dependencies

- **Blocks:** [sase-26s.1.5](sase-26s.1.5.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [sase-26s.1.7](sase-26s.1.7.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26s.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.1/README.md) | [sase-26s.1.1](sase-26s.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@f8ea145`](https://github.com/sase-org/sase-core/commit/f8ea145fdc469bd6ba9b3a144f985d6777829e0f) | fix(bead-read-model): rebuild a cache from an older schema in place | [sase-26s.1.1](sase-26s.1.1.md) | 2026-12-28 18:58:31 EST |
| sase | [`4689e11`](https://github.com/sase-org/sase/commit/4689e119399586558010ad2e9c29025570f47a4c) | fix(bead): rebuild bead caches left on an older schema | [sase-26s.1.1](sase-26s.1.1.md) | 2026-12-28 18:59:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26s.1.1][1] | Review bead changes before closing | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.1/README.md

<!-- sase:referenced-by:end -->
