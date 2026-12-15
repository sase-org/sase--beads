# Bead: sase-18l — Retire legacy\_agent\_family\_syntax

[Bead Pages](../README.md) / sase-18l

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `legacy_agent_family_syntax`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17m.4.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17m.4.1.6/README.md) · **Size:** small
**Created:** 2026-09-24 20:00:39 EDT · **Closed:** 2026-10-10 06:50:47 EDT

## Flag

- **Key:** `legacy_agent_family_syntax`
- **Remove by date:** `2026-12-23`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

SASE silently accepts the retired agent-family spellings as aliases of their agent-session replacements: %id(..., family=...), the family:/kind:family agent queries, --next-fork family, gate "fork": "family", and SASE_AGENT_FAMILY_ATTACH.

---

\## Feature flag `legacy_agent_family_syntax` · sunset

- **On:** SASE silently accepts the retired agent-family spellings as aliases of their agent-session replacements: %id(..., family=...), the family:/kind:family agent queries, --next-fork family, gate "fork": "family", and SASE_AGENT_FAMILY_ATTACH.
- **Off:** SASE rejects those spellings with an error naming the agent-session replacement and ignores the legacy environment variable.

**Remove when:** No maintained prompt, xprompt, skill, saved query, gate spec, or config in the sase-org repos or chezmoi still uses a retired agent-family spelling, and a sase release with agent-session syntax has shipped.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T10:50:47Z · sase-1jc.5] Authorized by epic sase-1jc identity-aliases retirement (user requested clean slate; supersedes dossier waiting dates). Removed legacy_agent_family_syntax enum/definition from src/sase/feature_flags/registry.py and regenerated sase.schema.json; family/session alias normalization in src/sase/agent/legacy_agent_family_syntax.py is now unconditional (conflict errors, canonical output, durable readers preserved; Rust hidden family alias untouched per plan). Evidence: tests/agent/test_legacy_agent_family_syntax.py converted to unconditional regressions plus tests/test_agent_search_cli.py, test_plan_direct_approval.py, test_retry_edit_prompt_name.py, terminology guards — 81 focused tests green.

## Lineage

```mermaid
flowchart TD
    n0["sase-18l: Retire legacy_agent_family_syntax [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jc.12][1] | Audit dossier closure for clean-slate ledger | 1 |
| read-by | [agent:sase-1jc.5][2] | Read identity-alias dossiers for phase 5 | 1 |
| read-by | [agent:sase-1jm.1][3] | Confirm feature-flag lint residue status before recording the existing follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.1/README.md

<!-- sase:referenced-by:end -->
