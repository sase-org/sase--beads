# Bead: sase-11u — Retire agent\_holds

[Bead Pages](../README.md) / sase-11u

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `agent_holds` · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11l.5.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-11l.5.1.1.md) · **Size:** small
**Created:** 2026-09-16 14:01:25 EDT · **Closed:** 2026-09-18 12:43:52 EDT

## Flag

- **Key:** `agent_holds`
- **Remove by date:** `2026-12-15`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Previously Closed

> ↺ Closed 2026-09-18T14:36:55Z · done
>
> (none)
>
> Reopened 2026-09-18T15:29:58Z by `sase bead open`

## Description

Beta gate for the %hold prompt directive.

---

\## Feature flag `agent_holds` · beta

- **On:** %hold parses, arms durable holds at launch submission, and appears in editor completion.
- **Off:** any non-bare %hold fails to parse with an error naming the flag; bare %hold is inert prose; editors hide it.

**Remove when:** every sase-11l phase has landed and the flag-removal phase makes %hold unconditional.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-18T14:36:55Z · sase-11l.10] Removed the agent_holds registry/schema entry and deleted the disabled %hold branches in Python launch parsing/arming and Rust directive/editor/LSP contracts; targeted Python and Rust hold tests pass.

[2026-09-18T15:22:10Z · 0my--code] DISCOVERED ISSUE: On 2026-09-18 during remote screenshot verification, just check failed deterministically at lint (feature flags): tools/check_feature_flags rule 7 reports closed flag bead 'sase-11u' still has a surviving 'agent_holds' definition. This is not a flake; the gate failed twice on the same tree after fmt, ruff, keep-sorted, and mypy passed. The screenshot diff does not touch feature flags or agent_holds, so the closed Retire agent_holds bead still has incomplete removal work.

[2026-09-18T15:31:00Z · 0e.f0--1] Reopened during conflict repair because just check failed rule 7 on this checkout: the agent_holds registry/schema and gated runtime branches still survive, and no local reachable removal commit exists. The flag-removal work remains necessary before this bead can close again.

[2026-09-18T16:43:52Z · sase-11l.10--1] Removed the agent_holds registry/schema entry and deleted the disabled %hold branches so %hold is unconditional; rerunning feature-flag integrity before closing phase sase-11l.10.

## Lineage

```mermaid
flowchart TD
    n0["sase-11u: Retire agent_holds [closed]"]
```
