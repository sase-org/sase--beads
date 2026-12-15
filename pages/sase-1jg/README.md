# Bead: sase-1jg — Sunset the llm\_provider.retry.sase entry in favor of agent auto-restart

[Bead Pages](../README.md) / sase-1jg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1j6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j6.land.md) · **Size:** large
**Created:** 2026-10-09 23:15:17 EDT

## Description

\## Feature proposal

Evaluate and retire the llm_provider.retry.sase retry entry now that update-skew agent auto-restart (epic sase-1j6) recovers sase-originated pre-provider failures, so one mechanism owns them (proposed by sase-1j6.9).

Epic sase-1j6 deliberately left provider retry behavior untouched; retiring the retry entry needs its own evaluation of what it still covers.

## Lineage

```mermaid
flowchart TD
    n0["sase-1jg: Sunset the llm_provider.retry.sase entry in favor of agent auto-restart [ready]"]
```
