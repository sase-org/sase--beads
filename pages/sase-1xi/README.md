# Bead: sase-1xi — Say at launch when a plain path reference stays off the agents sidecar

[Bead Pages](../README.md) / sase-1xi

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xe.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.land.md) · **Size:** small
**Created:** 2026-12-12 20:56:19 EST

## Description

\## Feature proposal

Plain path references are pooled by `stage_prompt_artifact` and are now withheld by the same capture gate as `@file:` references. Only file-kind references print the "Captured @file references" notice (`_print_captured_file_ref_notice` in `src/sase/artifact_ref_prompt.py`), so a withheld plain path is silent and its link is just missing from the published prompt. Reuse `capture_outcomes` for both kinds.

The sase-1xe plan required the per-file outcome only in the existing @file notice. Privacy is already correct without this; only the explanation is missing.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xi: Say at launch when a plain path reference stays off the agents sidecar [ready]"]
```
