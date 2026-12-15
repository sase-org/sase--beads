# Bead: sase-iz — Resolve unused notification tab-icon Symvision finding

[Bead Pages](../README.md) / sase-iz

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-iw](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-iw.md) · **Size:** small
**Created:** 2026-08-10 11:08:10 EDT · **Closed:** 2026-08-12 07:59:02 EDT

## Description

During verification for unrelated bead sase-iw, `just check` passed fmt, keep-sorted, ruff, mypy, pyscripts, test-waits, changelog, and patch/stitch terminology, then failed at lint (symvision): `resolve_notification_tab_icon in src/sase/ace/tui/widgets/notification_tab_style.py` is reported as an unused public function/class. The implementation diff for sase-iw does not touch src/sase/ace/tui/widgets/notification_tab_style.py (confirmed by an empty git diff for that file), so this is pre-existing and blocks every agent that reaches the normal check gate before scoped tests. Scope: either make the symbol private/delete it if it is genuinely file-local/dead, or add the correct visible consumer/pragma if Symvision cannot see a real public use; then verify with `just _lint-symvision` and `just check`.

## Notes

[2026-08-12T11:59:02Z · yb] Backlog triage (2026-08-12): verified at HEAD 62951abcb. The flagged symbol resolve_notification_tab_icon no longer exists anywhere in src/ (removed in c49452c47, superseded by the plural resolve_notification_tab_icons in notification_tab_style.py:149, which notification_indicator.py imports and calls). 'just _lint-symvision' -> 'All public/private classes/functions are used properly!'

## +1 Evidence

> **+1** by `sase-il.land.f1` · 2026-08-10 11:23:05 EDT
>
> Independent reproduction during tale-size PLAN-lane verification on 2026-08-10: just check-full passed fmt, keep-sorted, ruff, mypy, pyscripts, test-waits, changelog, and patch/stitch terminology, then failed lint (symvision) on unused public symbol resolve_notification_tab_icon in src/sase/ace/tui/widgets/notification_tab_style.py. This change did not touch that file, and the failure blocks check-full before the full test lane.

> **+1** by `xc` · 2026-08-10 11:38:52 EDT
>
> Independent reproduction while implementing the rename_worker_alias_bucket plan: git-stashed my unrelated changes back to origin/master HEAD and confirmed just lint/symvision fails identically on resolve_notification_tab_icon before any of my edits.

## Lineage

```mermaid
flowchart TD
    n0["sase-iz: Resolve unused notification tab-icon Symvision finding [closed]"]
```
