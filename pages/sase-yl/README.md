# Bead: sase-yl — Retire queue\_directive

[Bead Pages](../README.md) / sase-yl

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `queue_directive`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-yj.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-yj.1.md) · **Size:** small
**Created:** 2026-09-08 18:14:31 EDT · **Closed:** 2026-09-09 08:48:54 EDT

## Flag

- **Key:** `queue_directive`
- **Remove by date:** `2026-12-07`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Beta gate for the %queue/%q split from %wait.

---

\## Feature flag `queue_directive` · beta

- **On:** Queue admission uses %queue/%q with positional runners and p=; %wait keeps dependencies and time floors and rejects retired queue keywords with migration errors.
- **Off:** Queue admission stays on %wait(runners=) and %wait(priority=); explicit %queue/%q is a useful error, is stripped from model input, and is hidden from completion.

**Remove when:** Runtime, editor, and all maintained producers use the split contract, so the Off branch can be deleted.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-09T12:48:54Z · sase-yj.land] queue_directive is retired: runtime/editor launch contract is unconditional on %queue/%q; registry has no queue_directive entry or disabled branch. Published-wheel directive corpus passed at sase-core-rs 0.32.53 with the queue contract guarded against floors below 0.32.52, linked-core directive corpus passed, Neovim LSP queue completion smoke passed, and just check passed after full-suite escalation.

## Lineage

```mermaid
flowchart TD
    n0["sase-yl: Retire queue_directive [closed]"]
```
