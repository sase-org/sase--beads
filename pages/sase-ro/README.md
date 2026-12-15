# Bead: sase-ro — Retire pluggable\_finalizers

[Bead Pages](../README.md) / sase-ro

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `pluggable_finalizers`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-rn.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-rn.3/README.md) · **Size:** small
**Created:** 2026-08-20 17:30:24 EDT · **Closed:** 2026-08-21 19:24:23 EDT

## Flag

- **Key:** `pluggable_finalizers`
- **Remove by date:** `2026-11-18`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | research:202608/finalizer_integrity_and_capabilities/finalizer_integrity_and_capabilities__b.md | Retirement flag bead is still open; these follow-ups are not removal blockers |

<!-- sase:links:end -->

## Description

Opt-in beta: SASE agent completion resolves host-owned pluggable finalizer plans instead of directly invoking the legacy commit finalizer.

---

\## Feature flag `pluggable_finalizers` · beta

- **On:** Normal SASE agent completion resolves a sealed host-owned finalizer plan and routes through the beta pluggable finalizer controller.
- **Off:** Normal SASE agent completion continues to call the existing provider-neutral commit finalizer path without finalizer plan resolution.

**Remove when:** Remove after the generic controller, built-in commit parity, declaration channel, plugin runtime, migration diagnostics, and documented soak gates have shipped without unexplained regressions.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-08-21T23:24:23Z · sase-rr.5.land] Host-owned pluggable finalizers are unconditional; the deprecated Off path, legacy controller entry point/config/environment bypasses, and beta compatibility writers are removed. Verified the parent phases and child integrity epic, nine live disposable-repository scenarios, 109 fresh focused integrity tests, static feature-flag definitions, no epic-symbol exemptions, and canonical generated skill deployment (140 unchanged targets, chezmoi applied). Independent unrelated full-suite failures are tracked on sase-rv, sase-iu, sase-jb, and sase-rj.

## Lineage

```mermaid
flowchart TD
    n0["sase-ro: Retire pluggable_finalizers [closed]"]
```
