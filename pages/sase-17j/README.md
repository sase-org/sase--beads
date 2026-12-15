# Bead: sase-17j — just check fails at lint (symvision): usage presentation split imports private helpers across new modules

[Bead Pages](../README.md) / sase-17j

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17a.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17a.land/README.md) · **Size:** small
**Created:** 2026-09-23 20:32:12 EDT · **Closed:** 2026-09-24 13:22:31 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-17c][1] | Same symvision private-import error block; plugins_browser half of the output |
| related | [bead:sase-17l][2] | Same symvision error block; sase-17j is the presentation-split half, this is the refresh-split third |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17c/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17l/README.md

<!-- sase:links:end -->

## Description

`just _lint-symvision` (and so `just check`, which stops before the test lane) fails on
master `37bf26429` with "Private functions/classes should not be imported" for helpers
that `d7faebddf` ("refactor(usage): split presentation.py into facade plus four modules",
toobig routine agent `toobig-5y.presentation.0`) now imports across the new modules:

- `src/sase/llm_provider/usage/presentation.py` imports privates from
  `_presentation_labels` (`_collector_health_label`, `_collector_health_style`, ...),
  `_presentation_render`, and `_presentation_snapshot`.
- `_presentation_labels.py`, `_presentation_render.py`, `_presentation_snapshot.py`
  cross-import privates from `_presentation_shared.py` (`_provider_rows`,
  `_window_rows`, `_optional_text`, `_string_list`, `_provider_collector_health`,
  `_remaining_label`, `_window_source_label`, `_window_status_label_for_provider`,
  `_usage_diagnostic_to_json`, `_format_number`, `_number`, ...). Because symvision
  matches by name, names like `_optional_text` / `_string_list` also list every other
  same-named private def in the repo; those are noise from this split, not separate
  defects.

Root cause: the split kept `_`-prefixed names while moving them into separate modules.
Fix: make the cross-module helpers public in the new private modules (the modules are
already `_`-prefixed, so public names inside them stay package-internal), or fold
helpers back so each is used only in its defining file. Same pattern as sase-13l,
sase-10n, sase-zk. The plugins_browser half of the same symvision output is sase-17c.

Discovered by sase-17a.land while landing epic sase-17a (proposal originated in
sase-17a.2's PROPOSED FOLLOW-UP note, which named only the plugins_browser half).

---

\## CI failure

- **Node:** `just _lint-symvision::usage presentation private-import`

Deterministic static lint failure: byte-identical symvision output with and without the land agent's changes stashed on master 37bf26429.

## Notes

[2026-09-24T17:22:31Z · 0qz--code] Fixed by symvision_green_master sweep on master base b69c86a04 (uncommitted working tree): presentation shared helpers renamed to public (finite_number, nonblank_text, failure_count, provider_collector_health, format_remaining_text), single-consumer helpers moved, label/snapshot helpers de-underscored per plan Step 1b. just _lint-symvision exits 0.

## +1 Evidence

> **+1** by `sase-17o.land` · 2026-09-24 10:25:52 EDT
> **Observed since:** 2026-09-24 09:21:17 EDT
>
> Independent reproduction by sase-17o land (2026-09-24, master 7d2272588 + sase-17o land refactor): sase tool run check stops at lint (symvision) with the 'Private functions/classes should not be imported' list (llm_provider/usage/_refresh_*, _presentation_*, plugins_browser_install_*). Also proposed as PROPOSED FOLLOW-UP by phase sase-17o.2 (66 violations identical on clean HEAD). Blocks every agent's just check before toobig/validate/tests.

> **+1** by `sase-17m.3.1.land` · 2026-09-24 11:38:46 EDT
> **Observed since:** 2026-09-24 10:51:12 EDT
>
> Independent repro by sase-17m.3.1 land agent (proposed by phases sase-17m.3.1.3/.5/.6 as a pre-existing just check blocker) at master 77e0cfb6c (2026-09-24, sase tool run 055d3a304ad3): lint (symvision) fails with 73 private-import violations; the file set includes llm_provider/usage/_presentation_shared.py, _presentation_labels.py and _presentation_snapshot.py (plus same-named _optional_text/_string_list/_number/_format_number definitions elsewhere). None are in agent-session rename files.

## Lineage

```mermaid
flowchart TD
    n0["sase-17j: just check fails at lint (symvision): usage presentation split imports private helpers across new modules [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0qe.f0--1][1] | checking whether current symvision failure duplicates this task | 1 |
| read-by | [agent:sase-17q][2] | Need candidate report to check semantic duplicate with observed symvision failure | 1 |
| read-by | [agent:toobig-5y.test_xprompt_vcs_project_completion.0][3] | Need error block to compare against my symvision output | 1 |
| read-by | [agent:toobig-9l.preview.0][4] | Check whether the prior usage-presentation split lint task is a duplicate or only a related occurrence | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0qe.f0.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17q/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5y.test_xprompt_vcs_project_completion.0/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-9l.preview.0/README.md

<!-- sase:referenced-by:end -->
