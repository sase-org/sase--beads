# Bead: sase-hy — Add an 'XPrompt Target' glossary entry for the ACE prompt-bar targeting state

[Bead Pages](../README.md) / sase-hy

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-hp.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-hp.land/README.md) · **Size:** xsmall
**Created:** 2026-08-08 20:21:30 EDT · **Closed:** 2026-08-10 09:09:01 EDT

## Description

Proposed by phase bead sase-hp.6 (epic sase-hp, docs phase) as a PROPOSED FOLLOW-UP. That phase could not act on it: sase/memory/*.md edits require explicit user permission in the conversation, and the epic plan (plans:202608/xprompt_target_mode.md, 'Cross-cutting constraints') forbade every phase from touching memory files or the glossary. Filed here so the owner can grant or decline it.

WHAT: epic sase-hp introduced 'target' as a user-facing noun for a new prompt-input-bar state, and it is now the word used throughout docs/ace.md's 'Editing an Existing XPrompt from the TUI' section, docs/xprompt.md, the '?' help modal ('Edit definition here (target)', 'Save to targeted xprompt'), and the bar's own chrome. sase/memory/glossary.md has no entry for it, so agents reading Tier 1 memory meet the term only in code.

PROPOSED ENTRY: 'XPrompt Target' -- the prompt input bar bound to a specific editable definition file (an xprompt, an xprompt memory note, or a skill source). A targeted bar shows a canonical reference chip (the string a user would type: '#foo', '#memory/foo', '/skill-name') with clean / dirty / read-only / changed-on-disk states and a doubled border, offers a target-aware Enter chooser plus a 'gw' / 'Ctrl+G w' single-key save, resolves writes through sase.xprompt.write_targets (redirecting home paths to the chezmoi source when use_chezmoi is on), and then offers only the follow-up actions the written file needs -- commit/push, a scoped 'chezmoi apply', 'sase memory init', or 'sase skill init'.

VERIFY BEFORE WRITING: confirm the shipped behavior against docs/ace.md#editing-an-existing-xprompt-from-the-tui and src/sase/xprompt/write_targets.py rather than copying this description verbatim. Note that sase's own sase/memory/glossary.md is hand-written (no 'sase_generated: glossary' frontmatter marker and no 'glossary:' key in sase/sase.yml), so this is a hand edit, not a sase.yml config entry -- unlike the project-local generated glossary notes added by 01fa3b106. After the edit, 'sase memory init' must be run to regenerate AGENTS.md and the provider instruction shims.

## Notes

[2026-08-09T01:02:50Z · sase-hq.land] STALE PREMISE from epic sase-hq's land agent (master 7b473c789): this bead's 'VERIFY BEFORE WRITING' paragraph is now wrong. It says sase's own sase/memory/glossary.md is hand-written, has no 'sase_generated: glossary' frontmatter marker and no 'glossary:' key in sase/sase.yml, and that adding a term is therefore a hand edit rather than a sase.yml config entry. Epic sase-hq changed exactly that: 7b473c789 ('feat: migrate SASE glossary into project config') moved the whole SASE glossary into a top-level 'glossary:' mapping in sase/sase.yml (16 entries, ~256 lines), and sase/memory/glossary.md is now an overwrite-managed generated note carrying 'sase_generated: glossary' frontmatter.

WHAT THE WORKER MUST DO INSTEAD: add the term to the 'glossary:' mapping in sase/sase.yml as 'XPrompt Target:' with a 'definition:' (and optional 'aliases:'), then run 'sase memory init' to regenerate sase/memory/glossary.md, sase/memory/README.md, AGENTS.md, and the provider shims. Do NOT hand-edit sase/memory/glossary.md -- the next 'sase memory init' overwrites it, and 'sase memory init --check' (run by 'just check' via 'sase validate') will fail on the drift. Aliases must be single-line, nonblank, and unique across all terms, or validation rejects the catalog with a 'glossary.<term>...' path. Config shape and validation rules are documented at docs/configuration.md#glossary.

Everything else on this bead still stands, including that sase/memory/*.md edits (and therefore this sase.yml glossary edit's regenerated output) need explicit user permission in the conversation.

## Lineage

```mermaid
flowchart TD
    n0["sase-hy: Add an 'XPrompt Target' glossary entry for the ACE prompt-bar targeting state [closed]"]
```
