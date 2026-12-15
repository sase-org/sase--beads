# Bead: sase-181 — Retire ace\_command\_line

[Bead Pages](../README.md) / sase-181

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `ace_command_line`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17x.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17x.7/README.md) · **Size:** small
**Created:** 2026-09-24 13:25:05 EDT · **Closed:** 2026-09-24 20:20:43 EDT

## Flag

- **Key:** `ace_command_line`
- **Remove by date:** `2026-12-23`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

The TUI offers the Command Line panel through `open_command_line` and a Command Palette row.

---

\## Feature flag `ace_command_line` · beta

- **On:** The TUI offers the Command Line panel through `open_command_line` and a Command Palette row.
- **Off:** `open_command_line` only shows a notice and the palette has no Command Line row.

**Remove when:** The epic final phase flips `:` to the Command Line and `;` to the palette.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-25T00:20:43Z · sase-17x.land] Flag retired by sase-17x.12 (c83e3bd91): FeatureFlag.ace_command_line registry entry and flag.py deleted, Off branch removed, open_command_line bound to colon and palette row unconditional. Verified at master 55936f429: no ace_command_line references remain in src/, tools/check_feature_flags only reports this live bead as missing its definition. Closed by the sase-17x land agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-181: Retire ace_command_line [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17x.7][1] | panel-shell needs ace_command_line flag registry entry | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17x.7/README.md

<!-- sase:referenced-by:end -->
