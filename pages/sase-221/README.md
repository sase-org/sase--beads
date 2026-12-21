# Bead: sase-221 — Unwedge toobig\_split with fail-fast waits, swap-safe coordinators, and a single-file worst-first queue

[Bead Pages](../README.md) / sase-221

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7h.plan.md) · **Assignee:** `sase-221.land`
**Created:** 2026-12-21 11:57:02 EST · **Closed:** 2026-12-21 15:50:15 EST
**Plan:** [202612/toobig\_split\_unwedge.md](https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/toobig_split_unwedge.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md

<!-- sase:links:end -->

## Description

One failed or interrupted split can never stall toobig_split for more than one scan cycle. Detached launch-admission coordinators survive code swaps and schema bumps without freezing. toobig_split drains the oversized-file backlog worst-first, one file per scan, without poison-pill retries. Today's wedged toobig-bh batch is cancelled cleanly after the fix is deployed on athena.

## Notes

[2026-12-21T18:44:30Z · sase-21s.5] DISCOVERED ISSUE: just _lint-symvision on master ab5dfd5793/a16fe2aeab reports unused public reap_spawned_runner_pids in src/sase/agent/launch_admission_engine.py, introduced by 1e0a539e6d (sase-221.2, swap-aware launch-admission coordinator). It is used only in its defining file and/or tests, so just check stops at lint (symvision) before its test lane. Evidence: sase tool run 0b42e879bb00d6cc9a3bd7636480d725 (triage: KNOWN, no owner). Likely fix: privatize it, or add a real cross-module consumer.

[2026-12-21T20:28:16Z · sase-221.land] LANDING TRIAGE (sase-221.land) of every child PROPOSED FOLLOW-UP:
(1) sase-221.1 #1 + sase-221.3 #1 (four pre-existing ACE unused-public symbols): duplicate. Corroborated sase-21y (+1, projected_detail_row_version/provider_badge_markup). DismissedLookupIndex/dismissed_lookup_for_snapshot are already a DISCOVERED ISSUE on active epic sase-21z (sase-21z.2). No new task.
(2) sase-221.2 #1 (sase-core double-fork in spawn_prepared_detached_process + sase-core-revision.txt ratchet): created sase-228 (bug, medium, ready), linked to sase-221.2.
(3) sase-221.2 #2 + sase-221.4 #1 (sase-bob URI pragma symvision errors): declined. They are environmental: the linked sase-bob checkout was missing, and the errors clear after `sase repo open sase-bob`, as sase-221.3 #2 corrected and this landing reproduced. sase-221.4 added that recovery step to split_file guidance.
(4) sase-221.3 #2 (stale sase-21s.5 --epic-symbol rows): declined, already resolved. The Justfile has no sase-21s.5 rows and its comment says no git-mirror rows remain.
(5) sase-221.5 #1 (max_proposals>1 needs admission-order serialization without a runner named wait): declined. Reviewer decision max_proposals=one makes single-file scans the design, max_proposals>1 fails closed with a config error, and nothing needs multi-file scans. Not related to sase-1yb (bare %wait fan-out).
(6) sase-221.5 #2 (bridge tests skip without validate_task_dispatch): declined. The skip is a runtime hasattr capability check in bugyi-chops tests/test_toobig_split.py, so the tests re-enable themselves once the installed sase_core_rs exposes the function.
(7) sase-221.6 #3 (dry-run toobig_split writes the cooldown ledger): EPIC-CAUSED (sase-221.5), so it is epic work in the landing tale.
Also epic-caused and in the tale: the epic's own note #1 (unused public reap_spawned_runner_pids, sase-221.2), plus a landing finding: `sase axe batch cancel` SIGTERMs itself. cancel_chop_batches_for_clan -> cancel_typed_launch_request runs run_coordinator_in_bundle in-process, which writes started.json with the CLI's own pid. _report_cancelled then gets live_coordinator_pid == os.getpid() and stop_launch_admission kills its caller. That is the exit -15 sase-221.6 note #2 saw.
Not caused by the epic: a private _row_needs_live_watch import (sase-21z.7) and unused public AgentArtifactIndexChanges (sase-21z.9), recorded as a DISCOVERED ISSUE on sase-21z. EvidenceResolver/default_tracking_tip/path_at_tip come from 0e140835f4 (dev-1f.1), which owns them.
Integration: the five non-epic commits since a024bf1e32 (a9815610f3, a16fe2aeab, def619b3eb, e5749d15ae, 0e140835f4) touch the ACE TUI, SDD mirror, and artifact CLI only. None touches launch admission, AXE chop dispatch, batch CLI, or split_file, so nothing needed integrating.

[2026-12-21T20:50:15Z · sase-221.land--code] All six phases verified against sase commits a024bf1e32, 1e0a539e6d, 36def9cf36, f533b0fd82, ab5dfd5793, bugyi-chops ede093f, chezmoi 7d0a4f79 (live athena config: run_every 10m, max_proposals 1). Reviewer decisions honored: fail_fast, max_proposals one, split_floor fyi_700, retry_cooldown yes, legacy_coordinator operator. Folded beads sase-20m and sase-1gn are closed. Non-epic commits since a024bf1e32 (a9815610f3, a16fe2aeab, def619b3eb, e5749d15ae, 0e140835f4) touch ACE TUI, SDD mirror, artifact CLI only; none needed integration with launch admission, AXE chop dispatch, batch CLI, or split_file. Landing triage per LANDING TRIAGE note on sase-221: sase-228 filed (sase-core double-fork out of scope), sase-21y corroborated, sase-21z DISCOVERED ISSUE noted, no new task beads for declined items. Tale fixed: batch cancel self-SIGTERM via _escalate_pid self guard plus pre-cancel PID reporting in batch_cli; dry-run ledger writes skipped via _is_dry_run in bugyi-chops toobig_split; _reap_spawned_runner_pids privatized. Verify: sase focused tests 24 passed (batch_cli, coordinator_swap, coordinator) + 17 passed (clan dispatch); sase tool run check green except unrelated NEW symvision _row_needs_live_watch; exclude-file symvision shows only 8 unrelated unused-public findings with reap gone; bugyi-chops just check 159 passed, 3 skipped with lint/mypy/build/twine green. Operator deploy still owed (human-only): global sase reinstall and git pull of primary bugyi-chops checkout.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-221.1](sase-221.1.md) | AXE typed dispatch fails fast on failed wait\_on predecessors | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-221.2](sase-221.2.md) | Code-swap-aware and schema-safe launch-admission coordinator | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-221.3](sase-221.3.md) | sase axe batch list/cancel and recovery timestamp backfill fix | ✓ closed | medium | 2026-12-21 | 1 | 2 |
| [sase-221.4](sase-221.4.md) | split\_file macro Symvision hygiene | ✓ closed | small | 2026-12-21 | 1 | 1 |
| [sase-221.5](sase-221.5.md) | Worst-first single-file toobig\_split queue in bugyi-chops plus athena config | ✓ closed | medium | 2026-12-21 | 1 | 0 |
| [sase-221.6](sase-221.6.md) | Deploy on athena and cancel the wedged toobig-bh batch | ✓ closed | small | 2026-12-21 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-221: Unwedge toobig_split with fail-fast waits, swap-safe coordinators, and a single-file worst-first queue [closed]"]
    n1["sase-221.1: AXE typed dispatch fails fast on failed wait_on predecessors [closed]"]
    n2["sase-221.2: Code-swap-aware and schema-safe launch-admission coordinator [closed]"]
    n3["sase-221.3: sase axe batch list/cancel and recovery timestamp backfill fix [closed]"]
    n4["sase-221.4: split_file macro Symvision hygiene [closed]"]
    n5["sase-221.5: Worst-first single-file toobig_split queue in bugyi-chops plus athena config [closed]"]
    n6["sase-221.6: Deploy on athena and cancel the wedged toobig-bh batch [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n6
    n2 -.-> n3
    n2 -.-> n6
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-221.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.1/README.md) | [sase-221.1](sase-221.1.md) | 1 |
| [bbugyi200.athena.sase-221.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.2/README.md) | [sase-221.2](sase-221.2.md) | 1 |
| [bbugyi200.athena.sase-221.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-221.3.md) | [sase-221.3](sase-221.3.md) | 2 |
| [bbugyi200.athena.sase-221.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.4/README.md) | [sase-221.4](sase-221.4.md) | 1 |
| [bbugyi200.athena.sase-221.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.5/README.md) | [sase-221.5](sase-221.5.md) | 0 |
| [bbugyi200.athena.sase-221.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-221.6.md) | [sase-221.6](sase-221.6.md) | 0 |
| [bbugyi200.athena.sase-221.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-221.land.md) | [sase-221](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a024bf1`](https://github.com/sase-org/sase/commit/a024bf1e3272d1f2e664580db89cfd195a0c4490) | fix(macros): guide split file helper visibility | [sase-221.4](sase-221.4.md) | 2026-12-21 12:22:11 EST |
| sase | [`1e0a539`](https://github.com/sase-org/sase/commit/1e0a539e6d4faf64605e76d34f17b98dee44ccc5) | feat(coordinator): make launch-admission coordinator swap-aware and schema-safe | [sase-221.2](sase-221.2.md) | 2026-12-21 12:24:38 EST |
| sase | [`36def9c`](https://github.com/sase-org/sase/commit/36def9cf363d0628c21e09801016b66bcf97d117) | fix(axe): fail fast on failed typed waits | [sase-221.1](sase-221.1.md) | 2026-12-21 12:39:34 EST |
| sase | [`f533b0b`](https://github.com/sase-org/sase/commit/f533b0bd820cf9634feba1e4b20abf68c69b9297) | feat(axe): add batch list/cancel commands and fix recovery backfill timestamps | [sase-221.3](sase-221.3.md) | 2026-12-21 12:45:08 EST |
| sase | [`ab5dfd5`](https://github.com/sase-org/sase/commit/ab5dfd5793bea5103f1b008892f921b9528b1f05) | fix(axe): clear stale epic-symbol row, privatize batch\_cli helpers, fix test timestamps | [sase-221.3](sase-221.3.md) | 2026-12-21 13:21:33 EST |
| sase | [`b1f2fd8`](https://github.com/sase-org/sase/commit/b1f2fd86fdc84416c6547ff4908b05031f2086ee) | fix(axe): stop batch cancel from signaling itself, privatize runner reaper | [sase-221](README.md) | 2026-12-21 15:52:25 EST |
| sase--plans | [`sase--plans@4410e6e`](https://github.com/sase-org/sase--plans/commit/4410e6e8923bb542a3e300756eb3649bbddf2c2d) | chore(sase-221): mark toobig\_split\_unwedge plan done | [sase-221](README.md) | 2026-12-21 15:54:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21s.5][1] | Check whether sase-221 epic owns reap_spawned_runner_pids symvision leftover | 1 |
| read-by | [agent:sase-221.2][2] | Need parent epic scope and plan path | 1 |
| read-by | [agent:sase-221.5][3] | Need parent epic scope, phases, and notes for toobig-queue context | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21s.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.5/README.md

<!-- sase:referenced-by:end -->
