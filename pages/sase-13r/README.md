# Bead: sase-13r — test\_app\_import\_budget: TUI app import loads 3292 modules against a 3290 budget (deterministic, unattributed)

[Bead Pages](../README.md) / sase-13r

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4 · **Post-close +1:** +1 after close
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0nv--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0nv.md) · **Size:** large
**Created:** 2026-09-20 08:08:24 EDT · **Closed:** 2026-09-20 17:01:32 EDT

## Description

tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget
fails deterministically with `assert 3292 < 3290` (_MAX_MODULE_COUNT = 3290, line 13):
importing sase.ace.tui.app loads 3292 modules in a fresh interpreter, two over budget.

This is the module-count assertion, not the wall-clock flake tracked and closed as
sase-136 (which switched the elapsed check to process CPU time).

Found 2026-09-20 in workspace sase_31 while verifying an unrelated change. The count is
exactly 3292 in every run and at each of the five most recent commits (244442ee8,
9cfb06a54, 9231c9352, 65c8169f9, e65cc22ee, each run in a detached worktree), so no recent
commit moved it. A constant, environment-shaped number suggests the total depends on the
interpreter (this venv is Python 3.14) and the installed plugin set (sase-github and
sase-research-artifacts are installed by `just install`) rather than on master. Unverified
whether CI or other workspaces see the same count; confirm that first, then either raise
the budget with a recorded reason or cut two module imports from the TUI startup path.

---

\## CI failure

- **Node:** `tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget`

The module count is exactly 3292 on every run and at all five most recent commits checked in detached worktrees; it is a counted integer, not a wall-clock measurement, so it cannot vary with load. A rerun on the same tree never passed.

## Notes

[2026-09-20T14:12:52Z · 0o0] ROOT CAUSE AND FIX (found by the sase-11y.7 gate repair, 2026-09-20, workspace sase_32): the overrun is attributable, not unattributed or environment-shaped. Importing sase.ace.tui.app in a clean interpreter loads 3285 modules at eaa1cbf4d (before the Services-tab phase; passes the 3290 cap), 3292 at 244442ee8 and at 6087c0a8e. Six of the added modules are sase.service.{status,boot,config,paths,state,control}, pulled by two eager import edges that the sase-11y.7 phase added: src/sase/ace/tui/actions/axe_display/_data.py (c2befdbb3, module-level imports of sase.service.control/paths/status) and src/sase/ace/tui/widgets/bgcmd_list.py (92dd554c4, sase.service.status imported for a runtime isinstance check). The sase-11y.7 gate-repair change defers both (TYPE_CHECKING plus function-local imports inside the service-host-enabled branch; duck-typed enablement check) and does NOT raise the cap: the count is now 3286 and only sase.service and sase.service.restart are loaded. tests/ace/tui/test_app_import_budget.py now also asserts sase.service.status and sase.service.control are absent after the import, so a future eager edge fails with a named module. The change sits in that worktree pending its host-owned commit; once it lands this bead can be closed on evidence. One further module of the 3285 to 3292 growth is not attributed here; 3286 is 4 under the cap.

[2026-09-20T21:01:32Z · 0oe] CLOSED AS DUPLICATE (2026-09-20 triage). Same node and same defect as sase-13p: tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget failing on the module-count assertion (reported as 'assert 3292 < 3290' by both beads), and both beads carry the identical ROOT CAUSE note from 0o0 attributing the overrun to two eager sase.service import edges added by phase sase-11y.7. sase-13p was filed at 12:03:33Z and this bead at 12:08:24Z, so sase-13p is canonical.

No evidence is lost: this bead's unique evidence -- the constant 3292 across five commits replayed in detached worktrees, and the observation that adding 3 non-TUI modules did not move the count -- is carried forward as a note on sase-13p. That note also records that both eager import edges have since been removed and the failure has changed shape: the node now fails 'assert 3290 < 3290', a strict-boundary saturation at the cap rather than a two-module overrun. This bead's own hypothesis (that 3292 was environment-shaped, depending on the Python 3.14 interpreter and the installed plugin set, and might need the budget raised) is superseded by that evidence: the count was attributable to specific commits, and raising the cap is still not the remedy. Remaining work is tracked on sase-13p. Do not corroborate this bead; put further evidence on sase-13p.

## +1 Evidence

> **+1** by `sase-iu` · 2026-09-20 09:17:31 EDT
> **Observed since:** 2026-09-20 08:38:04 EDT
>
> Independently reproduced 2026-09-20 in workspace sase_33 at clean master 86ff62c08 (also with my 2-file diff stashed): tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails deterministically in isolation with 'assert 3292 < 3290'. Surfaced when the diff-scoped lane escalated to the full suite during sase-iu.

> **+1** by `0ny--code` · 2026-09-20 09:30:57 EDT
> **Observed since:** 2026-09-20 08:31:47 EDT
>
> Independently reproduced on a stashed-clean tree at master 86ff62c08: tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails with the identical `assert 3292 < 3290`. Useful attribution data: a change that added 3 non-TUI modules (service/effective_env.py, lease retryability imports) left the count at exactly 3292 before and after, so the overage pre-dates it and those modules are outside the TUI import chain.

> **+1** by `0nv.f0--code` · 2026-09-20 10:49:55 EDT
> **Observed since:** 2026-09-20 09:53:14 EDT
>
> Independent reproduction (2026-09-20, service_git_credentials plan work): `tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget` fails with `assert 3292 < 3290` both with my change and with it stashed on clean master 52b028394, so the count is unchanged by my edits (which add no import-graph modules).

> **+1** by `0o9--code` · 2026-09-20 17:02:56 EDT · **post-close evidence**
> **Observed since:** 2026-09-20 16:06:42 EDT
>
> Independent reproduction 2026-09-20 on origin/master ec7dbbfdf (workspace sase_32, Python 3.14 venv after `just install`): the assertion reads `assert 3290 < 3290`, i.e. module_count is exactly the cap, so the strict `<` fails. This bead reports 3292 from sase_31, so the count differs by 2 between workspaces at nearby SHAs, which supports the environment-shaped hypothesis (interpreter or installed plugin set). It is identical on a clean tree and with my diff applied, which adds no modules to the TUI import path. Sibling task sase-13p covers the same test.

## Lineage

```mermaid
flowchart TD
    n0["sase-13r: test_app_import_budget: TUI app import loads 3292 modules against a 3290 budget (deterministic, unattributed) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-14n.15.land][1] | Parent epic readiness recheck | 1 |
| read-by | [agent:sase-16y.land][2] | Candidate duplicate for import budget breach | 1 |
| read-by | [agent:sase-1h9.land][3] | Need close reason and whether the import-budget ratchet still accepts +1 | 1 |
| read-by | [agent:sase-1t3.6.1.land--1][4] | Check whether this existing CI task duplicates the failure observed in the required check run | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16y.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1h9.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1t3.6.1.land.md

<!-- sase:referenced-by:end -->
