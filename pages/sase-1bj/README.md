# Bead: sase-1bj — just symvision red: usage\_windows.py sase-telegram pragmas report 4 symbols unreferenced though telegram uses them via aliased/attribute access

[Bead Pages](../README.md) / sase-1bj

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1b1.8.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1b1.8.land.md) · **Size:** large
**Created:** 2026-09-27 17:28:34 EDT · **Closed:** 2026-10-26 13:54:13 EDT

## Description

`just symvision` (and so `just check` at lint) fails on clean master (59f5eff16) with four pragma errors in `src/sase/integrations/usage_windows.py` (lines 141, 467, 487, 517): `external repository 'https://github.com/sase-org/sase-telegram.git' does not reference symbol` for `usage_windows_report`, `resolve_usage_provider`, `request_usage_windows_refresh`, `live_usage_refresh_operations`. Added by 315746c2a (usage-windows integration facade, agent 0t6).

Yet sase-telegram origin/HEAD (00af5db, release 0.4.22) DOES use all four, but only indirectly: `src/sase_telegram/inbound_handlers/usage_command.py` lists them as string literals, imports them aliased (`usage_windows_report as _usage_report`), and calls them as `facade.usage_windows_report(...)` attribute access. Likely root cause: symvision's external-reference matcher does not count aliased imports / module-attribute access (or reads a different ref than origin/HEAD). Fix either the pragma form (e.g. a matcher-visible reference) or the matcher.

Reproduced 2026-09-27 by the sase-1b1.8 land agent twice (before and after fetching the linked sase-telegram checkout); also reported as PROPOSED FOLLOW-UP by sase-1b1.8.1 and sase-1b1.8.3. Blocks every agent's `just check` lint stage.

---

\## CI failure

- **Node:** `just symvision::src/sase/integrations/usage_windows.py`

Deterministic: identical 4 errors on every run, on clean trees, across three agents and a fresh telegram fetch.

## Notes

[2026-10-26T17:54:13Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. The four usage_windows.py '# symvision: https://github.com/sase-org/sase-telegram.git' pragmas remain but now validate: a local symvision run on HEAD (the _lint-symvision command line) prints 'All public/private classes/functions are used properly!', as does the Master Gate 40335100398 lint log.

## +1 Evidence

> **+1** by `sase-1b2.land` · 2026-09-27 18:26:23 EDT
> **Observed since:** 2026-09-27 17:18:33 EDT
>
> Independent repro by sase-1b2.land on master c78eb3805: symvision src/sase reports the 4 usage_windows.py sase-telegram pragma errors (lines 141/467/487/517) against the current telegram checkout 00af5db; telegram references the names only through a facade object in tests/test_usage_command.py. With those 4 stubbed, the only other symvision error is _segment_section_identity (sase-1b1.8.2, already noted on sase-1b1.8.4). Proposed by sase-1b2.20 note #4 (epic sase-1b2).

## Lineage

```mermaid
flowchart TD
    n0["sase-1bj: just symvision red: usage_windows.py sase-telegram pragmas report 4 symbols unreferenced though telegram uses them via aliased/attribute access [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1b1.8.4.land][1] | Need the candidate report | 1 |
| read-by | [agent:toobig-6y.test_xprompt_completion_spacer.0][2] | Check whether this recent Symvision report is the same root cause or related epic work as the runner kill provenance lint failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b1.8.4.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-6y.test_xprompt_completion_spacer.0/README.md

<!-- sase:referenced-by:end -->
