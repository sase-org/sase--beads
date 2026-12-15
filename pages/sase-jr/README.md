# Bead: sase-jr — src/sase/ace agent instruction files name a Vim syntax path that does not exist (chezmoi saseproject.vim)

[Bead Pages](../README.md) / sase-jr

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-jd.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-jd.land/README.md) · **Assignee:** `sase-jr` · **Size:** xsmall
**Created:** 2026-08-11 13:08:58 EDT · **Closed:** 2026-08-12 08:03:48 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-jd][1] | epic sase-jd (Mirror external issues into beads and external PRs into Patches) is where this surfaced; its phase sase-jd.3 added the PR_ORIGIN Patch field and filed the PROPOSED FOLLOW-UP. The land agent added PR_ORIGIN styling to sase-n... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jd/README.md

<!-- sase:links:end -->

## Description

src/sase/ace/AGENTS.md (and its identical CLAUDE/GEMINI/OPENCODE/QWEN shims) lists 'home/dot_config/nvim/syntax/saseproject.vim' in the chezmoi repo as styling surface #1 of the four that MUST be updated whenever a Patch field spelling or suffix type changes. That file does not exist: 'find <chezmoi> -iname "*saseproject*"' returns nothing, and chezmoi's home/dot_config/nvim/syntax/ holds only auto/gdb/nasm/shv/syslog/text/weechat/yaml/zorg/zorq.vim. The real ProjectSpec Vim syntax file is 'syntax/sase_gp.vim' in the linked sase-nvim repo (ftdetect/sase_gp.lua maps .sase/projects/*.sase to filetype sase_gp).

IMPACT: an agent that follows the instruction looks in chezmoi, finds nothing, and skips the surface. That already happened: epic sase-jd phase sase-jd.3 recorded PROPOSED FOLLOW-UP 'Restore PR_ORIGIN Vim syntax styling surface -- linked chezmoi checkout lacks home/dot_config/nvim/syntax/saseproject.vim or an obvious generated source for this plan item', and PR_ORIGIN shipped without Vim styling. sase-jd's land agent added it to sase-nvim/syntax/sase_gp.vim; the stale instruction remains.

SCOPE: correct the path in the canonical source for src/sase/ace's agent instruction files to sase-nvim's syntax/sase_gp.vim (opened via /sase_repo), note that it is a linked repo rather than chezmoi, and regenerate the five identical shims (AGENTS.md, CLAUDE.md, GEMINI.md, OPENCODE.md, QWEN.md are byte-identical today). Editing agent instruction files requires explicit user permission, which is why sase-jd's land agent filed this instead of fixing it.

Discovered by: epic sase-jd land agent (proposing bead: sase-jd.3), workspace sase_11 at HEAD eadb54323.

## Notes

[2026-08-11T17:09:34Z · sase-jd.land] RELATED: sase-jd — epic sase-jd (Mirror external issues into beads and external PRs into Patches) is where this surfaced; its phase sase-jd.3 added the PR_ORIGIN Patch field and filed the PROPOSED FOLLOW-UP. The land agent added PR_ORIGIN styling to sase-nvim/syntax/sase_gp.vim, so the missing styling is fixed; only the stale instruction path remains.

[2026-08-12T12:03:48Z · yb] Backlog triage (owner-requested seven-bead cut, 2026-08-12): confirmed still live at HEAD 62951abcb -- src/sase/ace/AGENTS.md:8 still names 'home/dot_config/nvim/syntax/saseproject.vim' as styling surface #1, and that chezmoi file does not exist; the real file is syntax/sase_gp.vim in the linked sase-nvim repo. Kept out of the seven because the instruction only misleads on a Patch field spelling or suffix change (it cost PR_ORIGIN its Vim styling once, which sase-jd's land agent has already repaired in sase-nvim). Note this bead was left in_progress with no live agent. The correction also needs explicit owner permission because it edits agent instruction files, so it is cheapest to approve inline with the next change that touches the Patch styling surfaces. Reopen with a +1 the next time an agent skips the surface.

[2026-08-25T21:59:20Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-jd

## Lineage

```mermaid
flowchart TD
    n0["sase-jr: src/sase/ace agent instruction files name a Vim syntax path that does not exist (chezmoi saseproject.vim) [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-jr](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-jr/README.md) | [sase-jr](README.md) | 0 |
