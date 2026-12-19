# Bead: sase-21m — Cross-host gateway bob/claim writer RPC and remote host\_completion observation

[Bead Pages](../README.md) / sase-21m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-20d.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.land/README.md) · **Size:** large
**Created:** 2026-12-19 14:35:54 EST

## Description

Planned Phase 2 follow-up from epic sase-20d (plan:202612/bob_task_bead_claim.md, Rollout and Follow-Ups item #2). Epic sase-20d delivers v1 writer-host parity on athena (with fail-open origin: bind fallback for #bob(...) and clean not_writer skip for /bob_claim off-writer). Phase 2 extends the Tailscale service.procs.gateway on athena / apollo / kellys_mbp with an authenticated bob/claim writer RPC to athena plus remote host_completion observation keyed by (origin_host, worker_agent, run_key) so athena stays the sole Bob vault writer while runs started on apollo and kellys_mbp get full origin: dispatch Agent Cards, enforced evidence, and truthful Review (aligned with sase.md#^better-bob).

---

\## Feature proposal

Extend the Tailscale service.procs.gateway on athena/apollo/kellys_mbp with an authenticated bob/claim writer RPC to athena plus remote host_completion observation keyed by (origin_host, worker_agent, run_key).

Epic sase-20d intentionally scoped v1 to writer-host parity on athena (governed by decisions:agents-sync-publish-only) with zero sase-core/gateway changes; cross-host RPC and remote completion observation require a separate multi-host epic.

## Lineage

```mermaid
flowchart TD
    n0["sase-21m: Cross-host gateway bob/claim writer RPC and remote host_completion observation [open]"]
```
