# Bead: sase-1ar — Retire legacy\_sase\_shell\_syntax

[Bead Pages](../README.md) / sase-1ar

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `legacy_sase_shell_syntax`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ab.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ab.3.md) · **Size:** small
**Created:** 2026-09-26 12:13:09 EDT · **Closed:** 2026-10-10 06:50:53 EDT

## Flag

- **Key:** `legacy_sase_shell_syntax`
- **Remove by date:** `2026-12-25`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1uy][1] | The documented compatibility spellings are the same legacy aliases covered by the completed retirement task. |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1uy/README.md

<!-- sase:links:end -->

## Description

SASE silently accepts the retired sase-shell spellings as aliases of their sase-turn replacements: `sase gate create --shell`, `--shell-status`, `--shell-stop-status`, and `--next-fork shell`; a gate spec's `"shell"` block, `"fork": "shell"`, and `"continuation_mode": "gate_shell"`; `sase proc list/run --shell`; and the `gate.shell.reclaim_grace_seconds` config key.

---

\## Feature flag `legacy_sase_shell_syntax` · sunset

- **On:** SASE silently accepts the retired sase-shell spellings as aliases of their sase-turn replacements: `sase gate create --shell`, `--shell-status`, `--shell-stop-status`, and `--next-fork shell`; a gate spec's `"shell"` block, `"fork": "shell"`, and `"continuation_mode": "gate_shell"`; `sase proc list/run --shell`; and the `gate.shell.reclaim_grace_seconds` config key.
- **Off:** SASE rejects those spellings with an error naming the sase-turn replacement; agent metadata, gate bundles, and proc rows written before the rename still load.

**Remove when:** no maintained prompt, xprompt, skill, gate spec, script, or config in the sase-org repos or chezmoi still uses a retired sase-shell spelling, and a sase release with sase-turn syntax has shipped.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T10:50:53Z · sase-1jc.5] Authorized by epic sase-1jc identity-aliases retirement (user requested clean slate; supersedes dossier waiting dates). Removed legacy_sase_shell_syntax enum/definition from src/sase/feature_flags/registry.py and regenerated sase.schema.json; shell/turn alias normalization in src/sase/agent/legacy_sase_shell_syntax.py is now unconditional (conflict errors, canonical output, durable readers preserved). Evidence: tests/agent/test_legacy_sase_shell_syntax.py converted to unconditional regressions plus terminology guards — 81 focused tests green across both dossiers.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ar: Retire legacy_sase_shell_syntax [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ao.3.land][1] | Need whether the live flag bead owns the missing definition follow-up | 1 |
| read-by | [agent:sase-1au.2][2] | Check whether this open retirement bead tracks the symvision private-import failure | 1 |
| read-by | [agent:sase-1jc.12][3] | Audit dossier closure for clean-slate ledger | 1 |
| read-by | [agent:sase-1jc.5][4] | Read identity-alias dossiers for phase 5 | 1 |
| read-by | [agent:sase-1jm.1][5] | Confirm feature-flag lint residue status before recording the existing follow-up | 1 |
| read-by | [agent:toobig-ai.test_admission.0][6] | Check whether the shell terminology failure duplicates the legacy syntax retirement task. | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ao.3.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1au.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.1/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-ai.test_admission.0/README.md

<!-- sase:referenced-by:end -->
