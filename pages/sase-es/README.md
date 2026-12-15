# Bead: sase-es — Trim full-help parser registrar imports

[Bead Pages](../README.md) / sase-es

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-en.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-en.land.md) · **Size:** small
**Created:** 2026-08-03 10:47:57 EDT · **Closed:** 2026-08-05 15:01:19 EDT

## Description

Deferred by epic bead sase-en in plans:202608/bead_show_speed.md; not caused by that epic. Narrow command dispatch now avoids unrelated registrars, but full parser construction for bare/help/completion paths still imports every registrar through parser_full_registrars. Fresh imports on the integrated tree average 194.9 ms for sase.main.parser_vcs and 121.4 ms for sase.main.parser_ace. Scope: make parser registration dependencies lightweight or lazy for full-help and completion paths while preserving byte-identical help, parser registry parity, and all command choices.

## Lineage

```mermaid
flowchart TD
    n0["sase-es: Trim full-help parser registrar imports [closed]"]
```
