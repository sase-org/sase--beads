# Bead: sase-1fj — Retire legacy\_xprompt\_syntax

[Bead Pages](../README.md) / sase-1fj

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `legacy_xprompt_syntax`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1eq.4.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eq.4.1.1.md) · **Size:** small
**Created:** 2026-10-03 06:04:12 EDT · **Closed:** 2026-10-10 05:53:16 EDT

## Flag

- **Key:** `legacy_xprompt_syntax`
- **Remove by date:** `2027-01-01`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

SASE silently accepts retired xprompt spellings as aliases of their macro replacements.

---

\## Feature flag `legacy_xprompt_syntax` · sunset

- **On:** SASE silently accepts the retired xprompt spellings as aliases of their macro replacements: `sase xprompt`, `sase path xprompts-*`, `xprompt-catalog` helper bridges; `xprompts`, `xprompt_aliases`, `auto_xprompt_menu`, `xprompt_placeholder_args`, `mentors[].xprompt`, `focus_xprompt`, `clear_xprompt_focus`, and `start_last_vcs_xprompt_in_editor`; `xprompts:` frontmatter; `sase/xprompts/`, `.xprompts/`, `xprompts/`, `~/sase/xprompts/`, `~/.xprompts/`, `~/xprompts/`, and `~/.config/sase/xprompts/<project>/`; `sase_xprompts` and packaged `xprompts/`; `SASE_XPROMPT_LSP_CMD`, `SASE_DISABLE_PLUGIN_XPROMPTS`, and `sase-xprompt-lsp` on PATH.

- **Off:** SASE rejects those spellings with an error naming the macro replacement, skips xprompt-named definition and plugin directories that doctor reports, and still loads pre-rename agent artifacts, proc rows, MRU/save-state files, skills manifests, and `%xprompts_enabled` regions.


**Remove when:** No maintained prompt, macro, skill, config, script, or plugin in sase-org, bugyi-chops, or chezmoi uses retired xprompt spellings; every maintained plugin ships `macros/` under `sase_macros` with a sase floor that reads it; and a release with macro syntax has shipped.


Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T09:53:16Z · sase-1jc.4] Authorized by epic sase-1jc phase sase-1jc.4 (retire_all_feature_flags plan). Removed legacy_xprompt_syntax enum member + registry definition; On-branch alias acceptance now unconditional across Python (legacy_xprompt_syntax module, config loader, discovery, LSP transport removed) and sase-core (macro_syntax, catalog loader, LSP init/env switch removed; core rev c24b6500 baseline + phase-4 core changes). Focused regs pass: test_legacy_xprompt_syntax, test_config_macro_frontmatter, test_macro_discovery_policy, terminology guards. sase-core gate green.

## Lineage

```mermaid
flowchart TD
    n0["sase-1fj: Retire legacy_xprompt_syntax [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0za.f0--1][1] | Inspect the two closed feature flag beads reported by the check | 1 |
| read-by | [agent:sase-1eq.4.1.1--3][2] | verify flag bead open for phase close note | 1 |
| read-by | [agent:sase-1jc.12][3] | Audit dossier closure for clean-slate ledger | 1 |
| read-by | [agent:sase-1jc.4][4] | dossier for legacy_xprompt | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0za.f0.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eq.4.1.1.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.4/README.md

<!-- sase:referenced-by:end -->
