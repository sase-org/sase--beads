# Bead: sase-yb — Recognize unsigiled extensionless relative directories in pager documents

[Bead Pages](../README.md) / sase-yb

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-xy.5.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-xy.5.land.md) · **Size:** medium
**Created:** 2026-09-07 20:15:11 EDT

## Description

Proposed by phase sase-xy.5.4 while verifying pager target integrity. The Rust document scanner recognizes ./docs/assets and extension-bearing paths, but docs/assets is not emitted as a link; repository-owned suffix resolution likewise indexes files rather than directories. Add a bounded, syntax-only recognition rule with explicit false-positive coverage, and keep directory resolution repository-aware after sase-xy.5 completes its in-scope resolver repair.

---

\## Feature proposal

Recognize unsigiled extensionless relative directory paths such as docs/assets as actionable pager links, with repository-aware directory landing.

Epic sase-xy.5 promises correctness for links already rendered by the pager; bare extensionless relative directories were not part of that prior recognition surface. Supporting them is an additive capability and needs separate false-positive policy.

## Lineage

```mermaid
flowchart TD
    n0["sase-yb: Recognize unsigiled extensionless relative directories in pager documents [ready]"]
```
