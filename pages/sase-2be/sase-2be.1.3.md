# Bead: sase-2be.1.3 — Delete 20 personal macros

[Bead Pages](../README.md) / [sase-2be.1](sase-2be.1.md) / sase-2be.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2be--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2be.md) · **Assignee:** `sase-2be.1.3` · **Size:** small
**Created:** 2027-01-01 21:05:54 EST · **Closed:** 2027-01-02 02:45:12 EST
**Plan:** [202701/delete\_unused\_features.md](https://github.com/sase-org/sase--plans/blob/main/202701/delete_unused_features.md)

## Description

personal_macros: remove the 20 named macros in chezmoi and verify retained callers.

## Notes

[2027-01-02T02:27:00Z · sase-2be.1.3] DELETION LEDGER: personal_macros, removed
scope: chezmoi, starting SHA 2d20e73226e1d38052e5f1397f0806d6daf741c8, home/dot_config/sase/sase.yml (81 lines deleted under macros:; no shared hunks)
gone: 20 personal macros in sase.yml: bd/review_tasks, codex3, m_agy, m_agy_pro, m_agy_pro_flash, m_cheap, m_codex, m_fable, m_flash, m_opus, m_qwen, m_sonnet, m_spark, nvim, perf, prs/compare (and its runtime prs snippet overlay), rchat, review_research_comments, split_epic, tale.
instead: Model size aliases (@xlarge, @large, etc.) or explicit %model:/%m: directives for model shortcuts; snipstop snippets for nvim, perf, and rchat; #plan %a:tale for tale; nothing for the remaining unused prompts.
why: 0 recorded uses since Nov 3, 2026 in the sase_delete_things critique, rechecked against 2027-01-01 prompt history, recent chats, and Footprint with 0 uses; cross-repo (chezmoi, sase, sase-core, sase-github, sase-telegram, sase-nvim, sase-bob, sase-research-artifacts, sase-listen, bugyi-chops, bob-cli, sase-spotify, snipstop) and active Bob vault/config sweeps found 0 live callers.
kept: 10 personal macros in sase.yml (actstat, bea, beau, codex, grill, if_so_plan, m_opus_codex, m_opus_sonnet, m_swarm, research_and_plan — used by Bryan, Bob task card recipes/extras in home/dot_config/bob/config.yml, home/sase/macros/pick_plan.md, and snipstop sase-scope snippets rap/rapp/rapb/saf/sas); home/sase/macros/{pick_plan.md,sshot.yml,svid.yml}; separate snipstop snippets nvim, perf, and rchat in home/dot_config/snipstop/snippets.yml.

[2027-01-02T07:45:12Z · sase-2be.1.3--1] Confirmed chezmoi update -a --force (monitor 9pknkvprfqjh) completed with exit 0 and updated live ~/.config/sase/sase.yml with zero chezmoi status/diff drift. Verified live ~/.config/sase/sase.yml omits all 20 deleted personal macros, preserves all 10 kept macros (actstat, bea, beau, codex, grill, if_so_plan, m_opus_codex, m_opus_sonnet, m_swarm, research_and_plan) plus all other 18 top-level config sections, and loads cleanly via sase config show, sase macro list (exact 10 config macros, 0 deleted), sase macro expand across all 10 kept macros and ~/sase/macros/{pick_plan,sshot,svid}, sase snippet list (146 snippets including nvim, perf, rchat, rap, rapp, rapb, saf, sas; prs overlay gone), and sase doctor (5/5 OK). Confirmed sase bead epic-symbols sase-2be.1.3 reports no leftovers.

## Dependencies

- **Blocks:** [sase-2be.1.17](sase-2be.1.17.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-2be.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2be.1.3.md) | [sase-2be.1.3](sase-2be.1.3.md) | 0 |
