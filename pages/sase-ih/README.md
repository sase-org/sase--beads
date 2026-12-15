# Bead: sase-ih — Resolve fmt-md-check failure on SASE memory Markdown

[Bead Pages](../README.md) / sase-ih

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ib.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-ib.3.md) · **Size:** xsmall
**Created:** 2026-08-09 14:20:49 EDT · **Closed:** 2026-08-10 09:06:58 EDT

## Description

Reproduction on 2026-08-09: running just check in the sase repo fails at the fmt markdown gate. The failing command is node_modules/.bin/prettier --check **/*.md, which reports [warn] sase/memory/build_and_run.md and exits nonzero before lint or tests run. The file is a canonical SASE memory note, and repo instructions forbid agents from editing sase/memory/*.md without explicit user approval. Scope: either apply the approved memory formatting workflow by editing the canonical memory note and running sase memory init, or adjust the Markdown formatting gate so canonical/generated memory files do not block ordinary repo checks when agents cannot edit them.

## Notes

[2026-08-10T12:33:41Z · sase-ib.land] NO LONGER REPRODUCES at master ee9603d31: `just fmt-md-check` (prettier --check '**/*.md') passes clean, so the build_and_run.md line-wrap drift this bead tracks is gone — commit 0c2d5dd71 'chore: format build_and_run.md' reformatted the file. Verified by sase-ib.land while landing epic sase-ib (phase sase-ib.3 filed this bead, and phase sase-ib.7 recorded the same drift as a PROPOSED FOLLOW-UP). If the generator itself still emits non-prettier output, that residual concern is worth keeping; the blocking symptom is not.

## Lineage

```mermaid
flowchart TD
    n0["sase-ih: Resolve fmt-md-check failure on SASE memory Markdown [closed]"]
```
