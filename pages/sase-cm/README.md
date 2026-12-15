# Bead: sase-cm — Regenerate stale sase\_beads provider skill files

[Bead Pages](../README.md) / sase-cm

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-1b.split\_file.tests.test\_bead.test\_cli\_show.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-1b.split_file.tests.test_bead.test_cli_show.0/README.md)
**Created:** 2026-07-31 13:47:39 EDT · **Closed:** 2026-07-31 14:29:53 EDT

## Description

Discovered while running just check after splitting test_cli_show.py. SASE validation fails at init skills --check because five generated sase_beads provider skill files in the linked chezmoi source are stale (agy, claude, codex, opencode, and qwen). Run the generated-skills synchronization workflow and verify sase validate passes.

## Lineage

```mermaid
flowchart TD
    n0["sase-cm: Regenerate stale sase_beads provider skill files [closed]"]
```
