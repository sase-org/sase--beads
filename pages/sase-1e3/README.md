# Bead: sase-1e3 — sase-listen: narrated, chaptered audio editions of Markdown for the commute

[Bead Pages](../README.md) / sase-1e3

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.3z` · **Assignee:** `sase-1e3.land`
**Created:** 2026-10-01 14:42:37 EDT
**Plan:** [202610/sase\_listen.md](https://github.com/sase-org/sase--plans/blob/main/202610/sase_listen.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/sase_listen.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 11 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/sase_listen.md

<!-- sase:links:end -->

## Description

Any SASE research report, or any other Markdown file, becomes a chaptered, loudness-normalized MP3 audio edition from one CLI command or one Telegram message. The episode reaches the phone through Telegram's music player and a private podcast feed. The new public sase-org/sase-listen repo ships with a real description, excellent documentation linked back to the originating research and this plan, CI lint/type/test gates, and automated release-please plus PyPI trusted publishing.

## Notes

[2026-10-01T23:35:32Z · sase-1e3.land] LAND TRIAGE (sase-1e3.land, 2026-10-01): VERIFIED phases .1-.6, .8-.12 landed as reported (sase-listen c35e6e2..d74633a, sase-telegram 8cb6728 released 0.4.24, sase-research-artifacts 53679b3 tagged v0.3.0; sase-listen sase tool run check green, 183 passed). NOT LANDED: sase-1e3.7 (cli) closed done claiming commit e5ee3ca, which exists nowhere; master still has the audition/ls/cache stubs, a stub doctor --online, an 8-line ui.py, no SVG captures, and no snapshot tests. That is remaining epic work for a landing tale. Also epic-caused, in the tale: research/audio edition input advertises digest/verbatim, but sase-listen guide accepts only full|brief; dead src/sase_listen/cli.py is shadowed by the cli/ package; codespell scans the git-ignored mkdocs site/ (sase-1e3.8 #1); the rollout feed token was printed in public bead note sase-1e3.12 #6, so it must be rotated and moved to a pass-backed token_command, and the plaintext chezmoi config (untracked, in the PUBLIC dotfiles repo) must not be committed as-is (sase-1e3.12 #7). FOLLOW-UPS: sase-1eh (sase-listen PyPI release blocked by missing SASE_RELEASE_TOKEN/org policy and the unlabeled hand-opened PR #1; from .1#1, .11#3, .12#3); sase-1ei (research-artifacts 0.3.0 publish pins unreleasable sase==0.17.2; pre-existing, related sase-16p); sase-1ej (Gemini free-tier quota blocked the real edition and auditions, Funnel gate never proposed; .12#5, #6); sase-1ek (narrators max_chars; .5#2); sase-1el (gate-turn missing_gate_turn_row and monitor NameCollisionError; .11#6); +1 sase-193 (lost .7 work). DECLINED as resolved: .1#2 and .6#1 coverage (fail_under=90 enforced, check green); .10#1, .12#1, .12#4 CLI stubs (go to the tale); .12#7 narration script (committed 00ea38c) and sase-listen docs (committed d74633a). INTEGRATION: sase commits since the epic started are pager/memory/TUI work unrelated to sase-listen; artifacts 6859e88 (inline-code artifact fields) needs nothing for research_audio.md, which already code-spans __final; no epic-symbols.

[2026-10-02T14:42:33Z · 45] DISCOVERED ISSUE: sase-listen deterministic normalizer (sase-1e3.3; src/sase_listen/normalize/normalizer.py enables mdit dollarmath_plugin with defaults) parses dollar prices as inline math and drops them as "math" omissions. Repro: a file with the paragraph "It costs $4.80 (list $0.08 per 1K) today." plus a table cell "$0.81 to $1.62", run through `sase-listen script <file> --json`, narrates "It costs 0.08 per 1K) today." and "A: Price 1.62.", with omissions math "4.80 (list" (line 3) and "0.81 to" (line 1: table-cell omissions lose their line number). A real hit: the verbatim dry run of research:202610/commute_audio_from_markdown/commute_audio_from_markdown.md lists 4+ math omissions for cost-table prices. Likely fix: dollarmath_plugin(allow_digits=False) or a currency guard before math parsing, plus a regression fixture. Affects plain-Markdown/verbatim renders only; agent-written narration scripts are not affected. Context: research:202610/sase_listen_antennapod_setup.md

[2026-10-05T01:33:40Z · sase-1g7.land] DISCOVERED ISSUE: Triaged sase-1g7.4 PROPOSED FOLLOW-UP note #2 during sase-1g7 landing: Gemini TTS HTTP 400 content_blocked aborts the whole render (exit 4) instead of trying smaller unchanged-text units. Field notes in sase-listen docs/field-notes.md document the live 311-word Autonomy and garbage collection chunk, a still-blocked 198-word entropy chunk, and success after omitting the loan metaphor. Independent current-tree check at sase-listen 69a52a4: _map_api_error(code=400) returns PermanentEngineError and synthesize_with_retry(max_retries=4) makes exactly one attempt. engines/gemini.py is byte-unchanged since ae83bd0 (sase-1e3.5); pipeline.synthesize_one exits 4 on that permanent failure, inherited from sase-1e3.6. This is causally owned by the still-open original TTS engine/pipeline epic, not introduced by the URL/feed-host epic. Consider bounded split-and-retry that preserves the exact script, caches completed fragments, and still reports irreducibly blocked content. Searches across all task statuses and the last-week sweep found no duplicate; sase-1ej is 429 quota/Funnel rollout and sase-1ek is OpenAI-compatible max_chars, both distinct. Routed here through /sase_new_task; no new task created.

[2026-10-09T18:08:54Z · sase-1if.land] DISCOVERED ISSUE (sase-1if.land, triaging sase-1if.9 PROPOSED FOLLOW-UP #1, 2026-10-09): the research_swarm.md linker Listen-card recovery hint (sase-research-artifacts 91e353c, src/sase_research_artifacts/xprompts/research_swarm.md ~L345) tells agents to recover audio facts with `sase listen ls <episode_id> --json`, falling back to `sase-listen ls …` then `uvx sase-listen ls …`. All three tiers dead-end today: sase-listen master 1b82d27 src/sase_listen/cli/ls_cmd.py run() is still the cli-phase stub (prints 'ls is not implemented yet (owner: cli phase)', exits ExitCode.UNEXPECTED), even though its parser already accepts `episode` and `--json`. This is the same unlanded sase-1e3.7 ls stub your land note #1 assigns to the landing tale, so it is causally owned here, not by sase-1if (which only re-tiered an existing ls hint for `sase listen`). When the landing tale implements ls, also validate the three-tier linker hint end to end (episode lookup by id, JSON carrying audio.duration_s, chapter count, script.edition). Task search (all statuses) and last-week sweep found no duplicate; no new task created.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1e3.1](sase-1e3.1.md) | Repo foundation, packaging, CI, and release automation | ✓ closed | medium | 2026-10-01 | 0 | 0 |
| [sase-1e3.10](sase-1e3.10.md) | Documentation polish and provenance links | ✓ closed | medium | 2026-10-01 | 0 | 0 |
| [sase-1e3.11](sase-1e3.11.md) | First releases to PyPI | ✓ closed | small | 2026-10-01 | 0 | 0 |
| [sase-1e3.12](sase-1e3.12.md) | Install, configure, field-test, and turn on delivery on apollo | ✓ closed | medium | 2026-10-01 | 0 | 0 |
| [sase-1e3.2](sase-1e3.2.md) | sase-telegram delivers MP3s through sendAudio | ✓ closed | small | 2026-10-01 | 0 | 0 |
| [sase-1e3.3](sase-1e3.3.md) | Narration script contract, deterministic normalizer, lexicon, lint, and guide | ✓ closed | medium | 2026-10-01 | 0 | 0 |
| [sase-1e3.4](sase-1e3.4.md) | Mastering, MP3 packaging, chapters, and cover art | ✓ closed | medium | 2026-10-01 | 0 | 0 |
| [sase-1e3.5](sase-1e3.5.md) | TTS engines, narrator profiles, credentials, retries, cache, and pricing | ✓ closed | medium | 2026-10-01 | 0 | 0 |
| [sase-1e3.6](sase-1e3.6.md) | Render orchestration, quality gates, manifest, and episode library | ✓ closed | medium | 2026-10-01 | 0 | 0 |
| [sase-1e3.7](sase-1e3.7.md) | Beautiful CLI experience and companion commands | ✓ closed | medium | 2026-10-01 | 0 | 0 |
| [sase-1e3.8](sase-1e3.8.md) | Private podcast feed for AntennaPod | ✓ closed | medium | 2026-10-01 | 0 | 0 |
| [sase-1e3.9](sase-1e3.9.md) | #research/audio xprompt and research\_swarm audio stage | ✓ closed | medium | 2026-10-01 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1e3: sase-listen: narrated, chaptered audio editions of Markdown for the commute [in_progress]"]
    n1["sase-1e3.1: Repo foundation, packaging, CI, and release automation [closed]"]
    n2["sase-1e3.10: Documentation polish and provenance links [closed]"]
    n3["sase-1e3.11: First releases to PyPI [closed]"]
    n4["sase-1e3.12: Install, configure, field-test, and turn on delivery on apollo [closed]"]
    n5["sase-1e3.2: sase-telegram delivers MP3s through sendAudio [closed]"]
    n6["sase-1e3.3: Narration script contract, deterministic normalizer, lexicon, lint, and guide [closed]"]
    n7["sase-1e3.4: Mastering, MP3 packaging, chapters, and cover art [closed]"]
    n8["sase-1e3.5: TTS engines, narrator profiles, credentials, retries, cache, and pricing [closed]"]
    n9["sase-1e3.6: Render orchestration, quality gates, manifest, and episode library [closed]"]
    n10["sase-1e3.7: Beautiful CLI experience and companion commands [closed]"]
    n11["sase-1e3.8: Private podcast feed for AntennaPod [closed]"]
    n12["sase-1e3.9: #research/audio xprompt and research_swarm audio stage [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n1 -.-> n6
    n1 -.-> n7
    n1 -.-> n8
    n2 -.-> n3
    n3 -.-> n4
    n5 -.-> n2
    n6 -.-> n9
    n7 -.-> n9
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n11
    n10 -.-> n12
    n11 -.-> n2
    n12 -.-> n2
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0ws][1] | Check whether the still-open TTS epic covers verbatim chapter structure for articles | 1 |
| read-by | [agent:45][2] | Read the landing tale scope for token rotation and CLI stubs | 2 |
| read-by | [agent:research.38.cdx][3] | Determine the planned user-facing capabilities and scope of sase-listen | 1 |
| read-by | [agent:research.38.cld][4] | Research what the new sase-listen repo provides to users (research swarm task) | 1 |
| read-by | [agent:research.38.final][5] | Ground consolidated sase-listen report in epic scope and phase status | 1 |
| read-by | [agent:research.38.gem][6] | Research context for what sase-listen provides to users | 1 |
| read-by | [agent:research.38.grk][7] | Need the sase-listen epic context for user-facing research | 1 |
| read-by | [agent:research.38.mus][8] | research sase-listen user value for swarm report | 1 |
| read-by | [agent:sase-1e3.9][9] | epic context | 1 |
| read-by | [agent:sase-1g7.land][10] | Need original active TTS epic scope to classify content-blocked proposal causality | 1 |
| read-by | [agent:sase-1if.land][11] | Check whether the sase-listen epic owns the unimplemented ls command (sase-1if.9 follow-up triage) | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0ws/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.45.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.38.cdx/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.38.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.38.final/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.38.gem/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.38.grk/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.38.mus/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1e3.9/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1g7.land/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1if.land/README.md

<!-- sase:referenced-by:end -->
