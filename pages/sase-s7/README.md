# Bead: sase-s7 — Retire typed\_launch\_units

[Bead Pages](../README.md) / sase-s7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `typed_launch_units`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-s6.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-s6.1/README.md) · **Size:** small
**Created:** 2026-08-22 14:27:16 EDT · **Closed:** 2026-10-10 00:12:30 EDT

## Flag

- **Key:** `typed_launch_units`
- **Remove by date:** `2026-11-20`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Description

Beta gate for typed launch units, %if, and %proc.

---

\## Feature flag `typed_launch_units` · beta

- **On:** Typed mixed Agent and Proc launch units plus %if and %proc parse and execute as one coherent feature.
- **Off:** Explicit %if and %proc uses are rejected with a precise error, hidden from completion, and never forwarded to a model; existing all-agent launches keep their current path.

**Remove when:** Mixed Agent/Proc launches, skipped admission, recovery, and both editor surfaces have operational evidence.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T04:12:30Z · sase-1jc.2] Epic sase-1jc authorizes retiring typed_launch_units (all 23 flags resolved enabled). Phase sase-1jc.2 removed the registry member/definition (Python), the Off-branch rejections and opt-in checks (Python macro/agent/AXE/LSP-env), and the Rust/LSP flag gates (unconditional typed diagnostics, completion, recipes, code actions; SASE_TYPED_LAUNCH_UNITS transport removed). Focused regressions pass: code-contract, directive-contract, plan-forms, wire-contract, queue/hold/identity/typed-plan suites. Full just-check gates follow in phase verification.

## Lineage

```mermaid
flowchart TD
    n0["sase-s7: Retire typed_launch_units [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.9.cld][1] | Understand %proc typed launch units epic and flag retirement for %proc->%tool research | 2 |
| read-by | [agent:research.9.final][2] | Confirm typed_launch_units flag retirement gate and due date | 1 |
| read-by | [agent:research.9.mus][3] | proc-to-tool rename research: typed_launch_units retirement status | 1 |
| read-by | [agent:sase-1jc.12][4] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9.mus/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->
