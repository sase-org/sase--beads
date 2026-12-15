# Bead: sase-qw — Jump to the last registered error with the ,L leader chord

[Bead Pages](../README.md) / sase-qw

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.07n](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.07n.md) · **Assignee:** `sase-qw.land`
**Created:** 2026-08-19 09:29:47 EDT · **Closed:** 2026-08-19 16:47:47 EDT
**Plan:** [202608/last\_error\_log\_jump.md](https://github.com/sase-org/sase--plans/blob/main/202608/last_error_log_jump.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/last_error_log_jump.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/last_error_log_jump.md

<!-- sase:links:end -->

## Description

When a SASE agent launch (or chop) fails, the error toast names a leader chord, and pressing that chord opens the Admin Center Logs tab already scrolled to the exact log entry for that failure instead of leaving the user to hunt through log sources.

## Notes

[2026-08-19T20:47:47Z · sase-qw.land_2] Verified all three closed phases against source and commits d4f6535c4 (sase-qw.1), 422c8c2c5 (sase-qw.2), 3285244e3 (sase-qw.3).

Phase 1: jump_to_last_error is bound to leader L in LeaderModeKeymaps, default_config.yml, the leader dispatcher, _LEADER_LABELS, the footer, all three help-modal binding files, and all three docs/ace.md Leader Mode tables. log_panel stays in _RETIRED_LEADER_KEYS; the new action id does not resurrect it. ,L is global (no _LEADER_TABS restriction).

Phase 2: log_launch_failure mints/returns error_id, stamps it on the JSONL record and on the human header via shared error_anchor(); the three production call sites (payloadless launch-proc failure, chop exception, chop failure outcomes) thread that id through. failure_messages.py exposes only notify_registered_error (LOG_PANEL_HINT / with_log_panel_hint deleted). The src-wide guard test keeps the chord hint in exactly one file. Session pointer is in-memory, lock-guarded, no disk I/O. ,L with a registered error passes log_error_target; with none still opens Logs and notifies.

Phase 3: RegisteredError plumbs base.py -> ConfigCenterModal -> config_center_catalog -> LogsPane into the existing thread worker. render_focused_log_detail does a bounded 5000-line scan, last-occurrence match, separator-aligned window, inverse-gold anchor line, header focus suffix, and aged-out notice. Scroll is scheduled after layout; _error_target is cleared so r returns to the ordinary tail. docs/configuration.md documents session scope. PNG golden config_center_logs_tab_focused_error_120x40 covers the focused entry.

INTEGRATION. Re-checked later commits through HEAD 4f2581243. log_launch_failure still has exactly those three call sites. No post-epic src/ path emits a look-at-the-logs toast outside notify_registered_error. Hard-disabled provider abort (sase-qx.5) and Launch Control/Update-panel work are pre-submit UX, not launch-failure log writes, so they correctly do not register. Later keymap/docs work (e9ed6a350 ,U Update panel) preserved the ,L row; git diff 13365a95b..HEAD over logs/, failure_messages.py, logs_pane*.py, keymaps, and default_config.yml is empty except label/docs/Update-panel wiring that still lists jump_to_last_error. No new leader key collides with L.

Landing stitch 4950f060c (prior sase-qw.land) regenerated the three ACE PNG goldens phase 1 made stale (footer_leader_overflow 120x40/80x30 and help_keymaps_changespecs_120x40), because the PNG suite is excluded from just check / just check-full.

FOLLOW-UP OUTCOMES (two PROPOSED FOLLOW-UP notes, both on sase-qw.2; none on .1 or .3):
- Re-keyed sase-qt.6/sase-qt.7 Memory* --epic-symbol entries: DECLINED. sase bead epic-symbols sase-qt reports none; Justfile has no sase-qt entries. sase-qt has since closed.
- sase init memory --check digest drift: DECLINED. Re-ran on this tree; it is green (exit 0).
No task beads created. Unrelated visual drift from later UI landings is already tracked on ready task sase-r5 (includes prompt_stack_g_prefix_hints and later footer/help goldens restaled after 4950f060c by the Update-panel label change) and in-progress epic sase-qy (query-bar goldens).

sase bead epic-symbols sase-qw reports no entries. parent_id is null; no parent bead to close.

Targeted tests at HEAD 4f2581243: 161 passed (keymap, dispatch, footer, launch log, error registry, registered-error toasts, launch-failure logging, logs pane/render). Prior land check-full at 13365a95b: 34652 passed / 2 failed, both tests/completion/test_snapshot.py, already owned by reopened epic sase-qv (monitor-start help digest), not this epic.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-qw.1](sase-qw.1.md) | Leader \`,L\` opens the Logs tab | ✓ closed | small | 2026-08-19 | 1 | 1 |
| [sase-qw.2](sase-qw.2.md) | Registered errors and error-anchored launch logs | ✓ closed | medium | 2026-08-19 | 1 | 1 |
| [sase-qw.3](sase-qw.3.md) | Logs pane focuses the registered error entry | ✓ closed | medium | 2026-08-19 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-qw: Jump to the last registered error with the ,L leader chord [closed]"]
    n1["sase-qw.1: Leader `,L` opens the Logs tab [closed]"]
    n2["sase-qw.2: Registered errors and error-anchored launch logs [closed]"]
    n3["sase-qw.3: Logs pane focuses the registered error entry [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-qw.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-qw.1/README.md) | [sase-qw.1](sase-qw.1.md) | 1 |
| [bbugyi200.athena.sase-qw.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-qw.2/README.md) | [sase-qw.2](sase-qw.2.md) | 1 |
| [bbugyi200.athena.sase-qw.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-qw.3/README.md) | [sase-qw.3](sase-qw.3.md) | 1 |
| [bbugyi200.athena.sase-qw.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-qw.land.md) | [sase-qw](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d4f6535`](https://github.com/sase-org/sase/commit/d4f6535c467906818a310534670f16140a70994b) | feat(ace): register the ,L jump\_to\_last\_error leader action | [sase-qw.1](sase-qw.1.md) | 2026-08-19 09:55:53 EDT |
| sase | [`422c8c2`](https://github.com/sase-org/sase/commit/422c8c2c57ad248a4e12e34c3e144eeb85ffb358) | feat(logs): stamp launch failures with a session error id | [sase-qw.2](sase-qw.2.md) | 2026-08-19 12:42:26 EDT |
| sase | [`3285244`](https://github.com/sase-org/sase/commit/3285244e3b1b2622a19ae76f31896e83b0f45ca6) | feat(tui): jump Logs pane to the registered error entry | [sase-qw.3](sase-qw.3.md) | 2026-08-19 13:40:49 EDT |
| sase | [`4950f06`](https://github.com/sase-org/sase/commit/4950f060c8d2919ab9b21499adbba0e6e0570ea1) | test(tui): refresh footer and help goldens for the ,L leader row | [sase-qw](README.md) | 2026-08-19 14:46:59 EDT |
