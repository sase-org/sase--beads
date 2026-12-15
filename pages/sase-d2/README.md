# Bead: sase-d2 — Refresh stale generated sase\_gate provider skills

[Bead Pages](../README.md) / sase-d2

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-cc](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-cc/README.md)
**Created:** 2026-08-01 08:05:35 EDT · **Closed:** 2026-08-01 08:19:27 EDT

## Description

While verifying sase-cc with just check, SASE validation failed only at init skills --check because five generated sase_gate provider SKILL.md copies in the chezmoi source need a +6-line refresh (agy, claude, codex, opencode, qwen). The current sase-cc changes touch only Rust bead CLI rendering and one fast-path test docstring, so generated skill deployment is distinct follow-up work. Reproduce with just check or .venv/bin/sase validate, then refresh the generated copies through the supported skill initialization workflow and verify validation passes.

## Lineage

```mermaid
flowchart TD
    n0["sase-d2: Refresh stale generated sase_gate provider skills [closed]"]
```
