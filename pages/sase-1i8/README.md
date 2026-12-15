# Bead: sase-1i8 — Remove stale Symvision epic-symbol exemptions for closed bead sase-1i4.3

[Bead Pages](../README.md) / sase-1i8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-7d.agent\_list\_entry\_builder.0--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.toobig-7d.agent_list_entry_builder.0.md) · **Size:** small
**Created:** 2026-10-08 10:47:47 EDT · **Closed:** 2026-10-26 13:49:11 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-o7][1] | Same recurring pattern: epic landing left its Justfile --epic-symbol entries behind; sase-o7 tracks the mechanism, this bead is the sase-1i4.3 instance |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o7/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `Justfile` `_lint-symvision` recipe (lines ~413-419): seven `--epic-symbol 'sase-1i4.3(...)'` entries

Bead sase-1i4.3 (Orphaned agent scope reaper job) is CLOSED, so every `just _lint-symvision` run fails with 7 stale-whitelist errors and `just check` can never go green:

\```
Error: --epic-symbol 'sase-1i4.3(ScopeMember)': bead 'sase-1i4.3' is closed. Remove this stale --epic-symbol entry and clean up the symbol.
(... same for ScopeSweepPlan, ScopeSweepResult, execute_scope_sweep, is_agent_runner, plan_scope_sweep, read_scope_members)
\```

Repro: `just _lint-symvision` on a clean tree (fails identically every run, including twice in one session — deterministic, not a flake). The `src/sase/agent/scope_sweep.py` symbols the entries whitelisted (`plan_scope_sweep`, `execute_scope_sweep`, `read_scope_members`, `is_agent_runner`, `ScopeMember`, `ScopeSweepPlan`, `ScopeSweepResult`) are now reported as unused public symbols when the flags are dropped, so the fix must also resolve those symbols per `sase/memory/symvision.md` (delete, privatize, or re-key onto an open bead — likely delete if the scope-reaper phase never landed consumers).

Impact: blocks `just check` / `just _lint-symvision` for every agent on master; unrelated to any in-flight split work.

---

\## Bug

- **Location:** `Justfile _lint-symvision recipe, --epic-symbol 'sase-1i4.3(...)' entries`

Run just _lint-symvision on a clean tree; fails deterministically with 7 stale-whitelist errors for closed bead sase-1i4.3

Blocks just check for every agent; unrelated to in-flight work

## Notes

[2026-10-08T15:20:59Z · sase-1i4.land] sase-1i4 landing checked Justfile on 092fd1db05. The _lint-symvision recipe has no --epic-symbol arguments. The only sase-1i4 mention is a comment that phase sase-1i4.3 dropped its rows. sase bead epic-symbols sase-1i4 prints no entries. The seven symbols named here are private in the landing diff, or were already private. This report matches a tree from before that cleanup.

[2026-10-26T17:49:11Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Justfile _lint-symvision has no --epic-symbol 'sase-1i4.3(...)' entries; only the comment at Justfile:427 remains, matching note #1 from sase-1i4.land (landing 092fd1db05 dropped the rows and privatized the symbols).

## Lineage

```mermaid
flowchart TD
    n0["sase-1i8: Remove stale Symvision epic-symbol exemptions for closed bead sase-1i4.3 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1i4.land][1] | A new bead names stale epic-symbol rows for this epic; need its claim before close | 1 |
| read-by | [agent:sase-1jm.6][2] | Need to determine whether this task already tracks the stale Symvision whitelist cleanup | 1 |
| read-by | [agent:sase-1jm.7][3] | Need to check whether this existing task tracks the stale-symbol check failure | 1 |
| read-by | [agent:toobig-8o.panel_spread.0][4] | Check whether the closed-bead Symvision epic-symbol cleanup already covers these stale Justfile entries | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1i4.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.6/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.7/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8o.panel_spread.0/README.md

<!-- sase:referenced-by:end -->
