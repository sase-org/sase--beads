# Bead: sase-17l — just check fails at lint (symvision): usage refresh split imports private helpers across new modules

[Bead Pages](../README.md) / sase-17l

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0qe.f0--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0qe.f0.md) · **Size:** small
**Created:** 2026-09-23 21:17:05 EDT · **Closed:** 2026-09-24 13:22:47 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-17c][1] | Same symvision error block; sase-17c is the plugins_browser half, this is the refresh-split third |
| related | [bead:sase-17j][2] | Same symvision error block; sase-17j is the presentation-split half, this is the refresh-split third |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17c/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17j/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `just _lint-symvision` (lint stage of `just check`)

Deterministic static-lint failure, not a test and not intermittent: reproduced on the
clean tree (changes stashed) with exit 1, same symbol list twice in a row.

`just _lint-symvision` fails with "Private functions/classes should not be imported"
for helpers that commit 8cc58fb06 ("refactor(usage): split refresh.py into facade plus
five focused modules") now imports across the new modules:

- `_refresh_submit.py` imports `_admit_one`, `_disabled_receipt`, `_normalize_execution`, `_normalize_origin` (and `_provider_*` eligibility helpers from `_refresh_eligibility.py`)
- `_refresh_execution.py` imports `_live_inline_providers`, `_record_inline_crash`, `_release_started`, `_run_inline_batch`, `_runner_payload`, `_submit_started_proc`
- `_refresh_triggers.py` / `_refresh_eligibility.py` cross-import `_mark_usage_refresh_due`, `_provider_cli_ready`, `_provider_has_probe_capability`, `_referenced_provider_ids`, `_resolve_requested_providers`
- `_refresh_model.py` / `_presentation_snapshot.py` surface `_UsageRefreshProviderResult`, `_display_provider_rows`, `_usage_diagnostic_to_json`

Root cause: the split kept `_`-prefixed names while moving them into separate modules.
Fix: make the cross-module helpers public in the new private modules (the modules are
already `_`-prefixed, so public names inside them stay package-internal), or fold
helpers back so each is used only in its defining file. Same pattern as sase-13l,
sase-10n, sase-zk, sase-17j, sase-17c. The presentation-split half of the same output
is sase-17j; the plugins_browser half is sase-17c; this bead is the refresh-split
third. Do not touch finalizers/declaration_manifest.py: its new `_assigned_bead_status`
/ `_host_close_bead_status` helpers are used only in-file and produce no symvision
errors.

---

\## CI failure

- **Node:** `just _lint-symvision`

Deterministic lint failure: reproduced on the clean tree (changes stashed) with exit 1 and an identical symbol list on repeat runs. Static analysis, not timing-dependent.

## Notes

[2026-09-24T17:22:47Z · 0qz--code] Fixed by symvision_green_master sweep on master base b69c86a04 (uncommitted working tree): UsageRefreshProviderResult made public, _resolve_requested_providers moved to _refresh_submit, _provider_has_probe_capability moved to _refresh_triggers, facade private re-exports removed per plan Step 1a. just _lint-symvision exits 0.

## +1 Evidence

> **+1** by `toobig-5y.test_xprompt_vcs_project_completion.0` · 2026-09-23 22:10:06 EDT
> **Observed since:** 2026-09-23 21:59:43 EDT
>
> Independent reproduction [2026-09-24Z, sase_29 workspace]: just check (sase tool run check) fails at lint (mypy passed? no - mypy failed first; ran just _lint-symvision directly) with the same private-import error block on a tree whose only diff is tests/test_xprompt_vcs_project_completion*.py split (test-only). Unrelated to that diff.

> **+1** by `sase-17q` · 2026-09-24 09:39:45 EDT
> **Observed since:** 2026-09-24 09:20:12 EDT
>
> Independent reproduction 2026-09-24Z (sase_37 workspace): sase tool run check fails at lint (symvision) with the same private-import error block on a tree whose only diff is the sase-17q stream-integrity fix plus one test file; reran symvision with those changes stashed and it fails identically on the clean tree, so the failure is pre-existing and unrelated to the sase-17q diff. Impact: just check stops before the test lane, so sase-17q was verified via the focused tests/test_bead/test_stream_integrity.py run (19 passed) instead.

> **+1** by `sase-17o.land` · 2026-09-24 10:25:41 EDT
> **Observed since:** 2026-09-24 09:21:17 EDT
>
> Independent reproduction by sase-17o land (2026-09-24, master 7d2272588 + sase-17o land refactor): sase tool run check stops at lint (symvision) with the 'Private functions/classes should not be imported' list (llm_provider/usage/_refresh_*, _presentation_*, plugins_browser_install_*). Also proposed as PROPOSED FOLLOW-UP by phase sase-17o.2 (66 violations identical on clean HEAD). Blocks every agent's just check before toobig/validate/tests.

> **+1** by `sase-17m.3.1.land` · 2026-09-24 11:38:22 EDT
> **Observed since:** 2026-09-24 10:51:12 EDT
>
> Independent repro by sase-17m.3.1 land agent (proposed by phases sase-17m.3.1.3/.5/.6 as a pre-existing just check blocker) at master 77e0cfb6c (2026-09-24, sase tool run 055d3a304ad3): lint (symvision) fails with 73 private-import violations; the file set includes llm_provider/usage/_refresh_execution.py, _refresh_submit.py, _refresh_eligibility.py, _refresh_model.py and _refresh_triggers.py. None are in agent-session rename files.

## Lineage

```mermaid
flowchart TD
    n0["sase-17l: just check fails at lint (symvision): usage refresh split imports private helpers across new modules [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17q][1] | Need candidate report to check semantic duplicate with observed symvision failure | 1 |
| read-by | [agent:sase-1bf.2--1][2] | Need the candidate report to test semantic duplicate | 1 |
| read-by | [agent:toobig-5y.test_xprompt_vcs_project_completion.0][3] | Need the candidate symvision report to test duplicate | 2 |
| read-by | [agent:toobig-9l.preview.0][4] | Check whether this existing private-import split failure is a semantic duplicate of the current agent-enter action finding | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17q/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1bf.2.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5y.test_xprompt_vcs_project_completion.0/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-9l.preview.0/README.md

<!-- sase:referenced-by:end -->
