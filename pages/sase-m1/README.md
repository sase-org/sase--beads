# Bead: sase-m1 — Consolidate %model completion filtering in sase-core

[Bead Pages](../README.md) / sase-m1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.01b](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.01b/README.md) · **Size:** medium
**Created:** 2026-08-14 11:52:11 EDT · **Closed:** 2026-08-24 13:29:00 EDT

## Description

Provider-qualified %model completion now deliberately implements the same filtering rules in Python (src/sase/xprompt/model_completion.py) and the Rust xprompt LSP (crates/sase_xprompt_lsp/src/server.rs). The approved provider_qualified_model_completion plan kept that duplication for landing-order safety, but the boundary-correct end state is to move the shared filter into sase_core, expose it through sase_core_rs for Python/ACE, and have the LSP call the same core implementation. Scope: preserve the current provider-row catalog wire shape, alias gate, first-slash provider scoping, nested slash-bearing model fallback, and version-skew behavior; update Python callers/adapters and Rust/Python tests without changing %model routing semantics.

## Lineage

```mermaid
flowchart TD
    n0["sase-m1: Consolidate %model completion filtering in sase-core [closed]"]
```
