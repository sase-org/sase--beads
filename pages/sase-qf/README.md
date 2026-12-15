# Bead: sase-qf — Retire prettier\_enabled

[Bead Pages](../README.md) / sase-qf

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `prettier_enabled` · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-pv.7.f0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-pv.7.f0/README.md) · **Size:** medium
**Created:** 2026-08-18 18:16:07 EDT · **Closed:** 2026-08-21 11:59:09 EDT

## Flag

- **Key:** `prettier_enabled`
- **Remove by date:** `2026-11-14`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Previously Closed

> ↺ Closed 2026-08-21T15:11:53Z · done
>
> (none)
>
> Reopened 2026-08-21T15:41:52Z by a status update

## Description

Format markdown with prettier when it is installed. SASE_DISABLE_PRETTIER remains a deprecated alias.

---

\## Feature flag `prettier_enabled` · sunset

- **On:** Markdown is formatted with prettier whenever prettier is installed.
- **Off:** Markdown formatting skips prettier entirely; the deprecated `SASE_DISABLE_PRETTIER` environment variable is the alias that reaches this branch.

**Remove when:** No workflow still needs a prettier escape hatch and `SASE_DISABLE_PRETTIER` is no longer exported anywhere.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-08-18T22:23:32Z · sase-pv.7.f0] PROVENANCE: this bead replaces sase-nx, the `flag`-issue-type bead that owned `prettier_enabled` from its creation at 2026-08-16T23:32:17Z by bbugyi200.athena.sase-nb.9 until epic sase-pv phase sase-pv.7 (migrate) deleted it on 2026-08-18. Feature flags are no longer their own bead type, so the old bead could not be converted in place -- the bead store's append-only guard makes `issue_type` immutable after `issue_created` -- and it was removed with `sase bead rm` and re-created here through `create_flag_bead`, the path `sase flag new` uses.

CARRIED OVER UNCHANGED: title, size (medium), kind (sunset), and both removal thresholds (2026-11-14 / 0.18.0). No deadline moved as a side effect of the migration.

AUTHORED FOR THE NEW REQUIRED FIELDS: `when_enabled`, `when_disabled`, and `remove_when` were drafted in the epic plan and each was verified against the code before it was written here. `src/sase/feature_flags/registry.py` now points `prettier_enabled` at sase-qf.

[2026-08-21T15:11:08Z · sase-ru.1] EVIDENCE (sase-ru.1): SASE_DISABLE_PRETTIER is unset in this environment. prettier is on PATH at ~/.config/nvm/versions/node/v22.14.0/bin/prettier. No repo workflow files export the alias. After retirement, leftover SASE_DISABLE_PRETTIER is ignored (collect_legacy_env_values returns {}), and format_with_prettier invokes prettier whenever shutil.which finds it, falling back on missing binary / CalledProcessError / TimeoutExpired. tools/check_feature_flags --static passed. Focused tests: test_format_with_prettier, test_markdown_print_width, ACE formatter-agreement/insert/open-line/shift, test_fork_workflow.

[2026-08-21T15:11:53Z · sase-ru.1] Retired prettier_enabled. Markdown is formatted with prettier whenever it is installed; missing prettier, CalledProcessError, and TimeoutExpired still no-op to the original text. SASE_DISABLE_PRETTIER is no longer mapped or honored. Verified: env alias unset and unused in repo workflows; tools/check_feature_flags --static green; focused formatter, markdown-width, ACE formatter-agreement, and fork-workflow tests passed.

[2026-08-21T15:42:40Z · sase-rm.13] Reopened during visual closeout verification on 2026-08-21 because tools/check_feature_flags rule 7 reported closed flag bead sase-qf while FeatureFlag.prettier_enabled and its runtime/env behavior still exist in this workspace. The flag-removal bead should stay open until the registry definition and remaining guarded behavior are actually removed on the landing tree.

[2026-08-21T15:59:09Z · sase-ru.1--1] Retired prettier_enabled (re-close after sase-rm.13 reopened from a workspace that still had the registry member). Markdown formats with prettier whenever it is installed; missing prettier, CalledProcessError, and TimeoutExpired still no-op to the original text. SASE_DISABLE_PRETTIER is unmapped and ignored. Tests hide prettier with a PATH stub that preserves sibling binaries plus an in-process shutil.which fake. Verified: venv FeatureFlag has no prettier_enabled; tools/check_feature_flags --static green; focused formatter, markdown-width, ACE prompt-ordered, fork-workflow, and prettier-fakes tests passed.

## Lineage

```mermaid
flowchart TD
    n0["sase-qf: Retire prettier_enabled [closed]"]
```
