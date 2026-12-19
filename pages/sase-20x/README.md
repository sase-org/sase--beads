# Bead: sase-20x — sase\_beads.md: document return-enforcement refusals and exemptions in Closing

[Bead Pages](../README.md) / sase-20x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** small
**Created:** 2026-12-19 08:55:45 EST

## Description

Proposed by phase sase-1yx.6.1.7.1.3 (forwarded via sase-1yx.6.1.7 and sase-1yx.6 note #6). The Closing section of sase/memory/sase_beads.md does not document return-enforcement refusals: a done-close on a bead with close_requires_return and no recorded return exits 2 with the `sase bead return` remedy (and is also validated before `/sase_final` accepts a close manifest). Document the refusal, the remedy, the exemptions (canceled, superseded, `--force` non-done, already-closed no-op), and delegated withheld parents.

---

\## Memory update

- **Path:** `sase_beads.md`

Update the Closing section of sase/memory/sase_beads.md to document return-enforcement refusals on done-closes (exit 2 with the `sase bead return` remedy and pre-acceptance check before `/sase_final`), exemptions (canceled, superseded, --force non-done, already-closed no-op), and delegated withheld parents.

## Lineage

```mermaid
flowchart TD
    n0["sase-20x: sase_beads.md: document return-enforcement refusals and exemptions in Closing [open]"]
```
