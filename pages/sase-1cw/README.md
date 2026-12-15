# Bead: sase-1cw — Machine-tab glossary strand still says the default tab renders as ⌨ local

[Bead Pages](../README.md) / sase-1cw

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.39--1` · **Size:** small
**Created:** 2026-09-29 19:42:30 EDT

## Description

\## Memory update

- **Path:** `glossary/machine-tab.md`

The local-machine-tab-label plan relabels the default machine tab: it now renders as `⌂ <machine name>` (the viewer's `id.machine_name`, `⌂ local` fallback when unset) with the teal home indicator, and a remote alias that collides with the local name (case-insensitive, plus a literal `local`) renders as `⌨ <alias>·remote`. Update the strand to state this rule.

---

\## Memory update

- **Path:** `glossary/machine-tab.md`

Update the machine-tab strand so it says the default tab renders as home-glyph plus machine name (the viewer's id.machine_name, home-glyph local when unset) with teal home styling, and that a colliding remote alias renders with the remote suffix rule.

## Lineage

```mermaid
flowchart TD
    n0["sase-1cw: Machine-tab glossary strand still says the default tab renders as ⌨ local [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:39--3][1] | check memory follow-up bead status for final report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.39.md

<!-- sase:referenced-by:end -->
