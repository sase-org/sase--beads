# Bead: sase-i4 — Align Rust bead-search snippets with the matching line

[Bead Pages](../README.md) / sase-i4

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-i1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-i1.land/README.md) · **Size:** medium
**Created:** 2026-08-09 08:54:00 EDT · **Closed:** 2026-08-10 09:08:41 EDT

## Description

Proposed by the explicit out-of-scope section of epic sase-i1 plan at plans:202608/bead_search_regex.md; this is a pre-existing parity gap, not caused by the epic. Reproduction on master a3a536a03: compact bead search for No item with that key finds sase-i1.1 and sase-i2.2 through later lines in their notes but renders the first non-empty notes line, which does not contain the query; full output exposes the matching later line. Python _single_line_snippet selects the matching line, while Rust crates/sase_core/src/bead/cli.rs single_line_snippet preserves the older first-line behavior. Scope: make the shared/core compact renderer select the matching non-empty line without changing match semantics, add parity regression coverage, publish the core fix, and adopt the released floor in sase.

## Lineage

```mermaid
flowchart TD
    n0["sase-i4: Align Rust bead-search snippets with the matching line [closed]"]
```
