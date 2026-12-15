# Bead: sase-rh — just check fails at lint (symvision): stale --epic-symbol entries for closed sase-rd.5

[Bead Pages](../README.md) / sase-rh

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3 · **↺ Reopened:** ↺2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.08m](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.08m.md) · **Size:** small
**Created:** 2026-08-20 12:30:52 EDT · **Closed:** 2026-11-01 14:29:38 EST

## Previously Closed

> ↺ Closed 2026-10-26T17:49:38Z · done
>
> Verified fixed on current master during backlog triage
>
> Reopened 2026-10-30T10:10:29Z by a +1 from @toobig-8u.reclaim.0--1

> ↺ Closed 2026-08-20T18:28:48Z · done
>
> 4f87eb4b2 removed both stale sase-rd.5 symvision waivers and the symvision gate now passes.
>
> Reopened 2026-10-20T23:52:50Z by a +1 from @toobig-8c.test_deck_split_pilot.0

## Description

\## CI failure

- **Node:** `just _lint-symvision`

`just check` fails at lint (symvision) before any test lane runs:

\```
Error: --epic-symbol 'sase-rd.5(update_snippet)': bead 'sase-rd.5' is closed. Remove this stale --epic-symbol entry and clean up the symbol.
Error: --epic-symbol 'sase-rd.5(SnippetsPanel)': bead 'sase-rd.5' is closed. Remove this stale --epic-symbol entry and clean up the symbol.
\```

Justfile still passes those two `--epic-symbol` flags (around lines 336-337) even though epic `sase-rd` (Snippet catalog, CLI, and ACE panel) is closed. The same error is produced by `just _lint-symvision` on this tree with no Justfile edits in the current diff. Removing the two stale entries is the fix; do not leave closed-bead epic-symbol waivers in the recipe.

This is unrelated to audited artifact-read metadata work; it blocks every agent's `just check` on this host because the gate runs before tests.

---

\## CI failure

- **Node:** `just _lint-symvision`

Deterministic: just _lint-symvision / just check fail with 'bead sase-rd.5 is closed. Remove this stale --epic-symbol entry' for both Justfile lines. A rerun on the same tree fails the same way; this is not intermittent.

## Notes

[2026-08-20T18:28:48Z · 08u] Verified on clean master b7bdd3185 by running just _lint-symvision: it exits successfully with All public/private classes/functions are used properly. Commit 4f87eb4b2 removed both stale sase-rd.5 epic-symbol entries from Justfile when the Snippets panel work landed. Neither closed-bead waiver remains, so the lint blocker described here is gone.

[2026-10-26T17:49:38Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Justfile _lint-symvision at HEAD carries no --epic-symbol rows at all; the sase-1nf.10.1.3 rows from the reopening +1 were dropped in 1a69c8947d, and lint is green in Master Gate 40335100398 at HEAD (recurring class, not a live failure).

[2026-11-01T19:29:38Z · sase-1pu.land] Backlog triage by sase-1pu.land (2026-11-01): closed as superseded by canonical sase-o7. The original sase-rd.5 instance was fixed long ago: 4f87eb4b2 removed those rows (see notes #1 and #2). Every later reopening came from a +1 for a different closed bead: sase-1nf.10.1.3 on 10-20, then sase-1pj.5.1.3, sase-1pj.4.1 and sase-1pj.5.1.4 on 10-30. Each is the close-time --epic-symbol lifecycle defect that sase-o7 tracks, and the 10-30 instances also appear as +1 evidence on sase-o7. Those closes all happened after the 8bea2e8414 close-guard fix, so sase-o7 stays open and is a seed of the next backlog epic. Future recurrences should +1 sase-o7.

## +1 Evidence

> **+1** by `toobig-8c.test_deck_split_pilot.0` · 2026-10-20 19:52:50 EDT
> **Observed since:** 2026-10-20 19:52:50 EDT
>
> Independently reproduced on 2026-10-20: just _lint-symvision and sase tool run check both fail because five --epic-symbol flags still name closed phase sase-1nf.10.1.3; the named check stops before the test lane. This is the same stale closed-epic whitelist failure as this bead, recurring with a new closed phase.

> **+1** by `toobig-8u.reclaim.0--1` · 2026-10-30 06:10:29 EDT
> **Observed since:** 2026-10-30 06:10:29 EDT
>
> Independent reproduction on 2026-10-30 at HEAD 302f58e9adf62e2d4b8c70d712fccecd14fe3174: just _lint-symvision and sase tool run check fail because Justfile still passes six --epic-symbol entries for closed beads sase-1pj.5.1.3 and sase-1pj.4.1. The named check stops before tests. This is the same recurring stale closed-bead whitelist root cause.
>
> **References:** file:explicit:bbaf17628d5b04a45a4d228a

> **+1** by `16a--1` · 2026-10-30 13:36:34 EDT
> **Observed since:** 2026-10-30 11:02:24 EDT
>
> Independent reproduction on 2026-10-30:  ToolRun 3ca0ba01382eb58f81f4b5063766ebe1 fails deterministically in lint (symvision) because Justfile passes eight --epic-symbol entries naming closed bead sase-1pj.5.1.4. The current implementation diff does not touch the Symvision invocation; this recurring stale closed-bead whitelist root cause stops check before pytest. See the retained ToolRun log.
>
> **References:** file:explicit:550fb2439c9eec33e4392004

## References

- file:explicit:bbaf17628d5b04a45a4d228a
- file:explicit:550fb2439c9eec33e4392004

## Lineage

```mermaid
flowchart TD
    n0["sase-rh: just check fails at lint (symvision): stale --epic-symbol entries for closed sase-rd.5 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:16a--1][1] | Confirm whether the independent closed-epic Symvision failure evidence was recorded after the accidental repeated check | 2 |
| read-by | [agent:toobig-8c.test_deck_split_pilot.0][2] | Compare the prior stale closed-epic Symvision whitelist report with the current lint failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.16a.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8c.test_deck_split_pilot.0/README.md

<!-- sase:referenced-by:end -->
