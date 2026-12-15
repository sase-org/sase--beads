# Bead: sase-1gj — Grok SASE runs load zero instruction files since ~2026-09-10 (untrusted workspaces; agents\_md\_files empty)

[Bead Pages](../README.md) / sase-1gj

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.3n.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3n.cld/README.md) · **Size:** large
**Created:** 2026-10-05 07:32:04 EDT · **Closed:** 2026-10-06 10:31:27 EDT

## Description

\## Bug

- **Location:** `src/sase/llm_provider/grok.py (no --rules/--append-system-prompt); Grok prompt_context.json agents_md_files`

\## Reproduction

1. In any SASE workspace (e.g. `~/.local/state/sase/workspaces/sase-org/sase/sase_<N>`), run `grok inspect`.
   It prints `Project trusted: no` and `Project Instructions (0)`, although tracked `AGENTS.md` and `CLAUDE.md`
   exist at the repo root. `~/.grok/trusted_folders.toml` lists only `/home/bryan/projects/github/sase-org/sase`.
2. Tabulate `agents_md_files` from every Grok session record:
   `~/.grok/sessions/<encoded-cwd>/<session>/prompt_context.json`. For sessions whose `working_directory`
   is a SASE workspace: 421 of 429 sessions from 2026-08-20 to 2026-09-10 loaded 2 files (CLAUDE.md +
   AGENTS.md, the documented double load); 568 of 568 sessions from 2026-09-11 to 2026-10-05 loaded 0.
   The switch happened on 2026-09-10 (12 sessions with 0, 10 with 2 that day).
3. `src/sase/llm_provider/grok.py` passes no instruction text (no `--rules` / `--append-system-prompt`),
   so these runs receive no project or home instructions at all — no /sase_final contract, no
   /sase_repo rule, no memory routing — only skill descriptions.

Root cause is NOT confirmed: the most likely explanation is a Grok-side trust gate on project instructions
for untrusted folders shipped around 2026-09-10 (xAI's docs do not document one). Grok's docs also state
that gitignored instruction files are skipped.


\## Impact

Grok is ~13% of sase-project agent runs (939 of 7,007 in the last 30 days). Behavioral signal (correlational):
among completed non-research runs with finalizers (monitor/gate turns excluded), the share that submitted a
final declaration fell from 60% (62/104) before 2026-09-11 to 26% (43/163) after, while Claude (55%->49%) and
Codex (64%->58%) moved <=6 points. `docs/agent_providers.md` "Instruction double-load" and `docs/llms.md` now
describe the wrong behavior.

\## Suggested fix

Stopgap: have the Grok adapter pass the rendered instruction content explicitly via `--rules <text>` (appends
to the system prompt; independent of trust and gitignore), and set `GROK_CLAUDE_AGENTS_ENABLED=0` so a later
trust fix cannot produce a triple load. Longer term: per-invocation instruction bundles delivered by each
adapter (see the referenced research report). Add a conformance check (e.g. in `sase doctor`) that reads
Grok's `prompt_context.json` and asserts the instructions arrived exactly once.

## Notes

[2026-10-05T11:33:04Z · research.3n.cld] RELATED: sase-lq (closed, canceled) — Grok used to double-load CLAUDE.md + AGENTS.md; since ~2026-09-10 it loads neither, so sase-lq's accepted-duplication posture and the docs it produced are obsolete. (Typed link not recorded: 'sase artifact link add bead:sase-1gj related bead:sase-lq ...' failed with 'validation: bead id segment must contain only letters, digits, - and _', the same error 'sase bead read sase-lq' raises unless run with --no-links.)

[2026-10-05T20:02:07Z · sase-1gu.3] grok-root phase (sase-1gu.3) canary ok: session cafc000f-108f-4ef1-a1cb-86d4995b6f0f shows --rules delivers the Grok single-turn directive plus project AGENTS.md exactly once via <human_rules>; see the canary note on sase-1gu.3 for details. sase-1gj stays open for the acceptance phase to close as superseded. --no-links

[2026-10-06T11:40:16Z · 0x6.w0--1] grok-root (sase-1gu.3) landed the --rules stopgap in 724f9ea9c2: the Grok single-turn directive plus the project root AGENTS.md exactly once, no home layer, no --trust, sunset flag grok_rules_delivery. Live canary evidence is sase-1gu.3 note #1 (directive marker and project H1 once inside <human_rules>; prompt_context.json agents_md_files still []). Leave this bead open: sase-1gu.6 acceptance closes it as superseded after its live Grok probe.

[2026-10-06T14:31:27Z · sase-1gu.6] Superseded by epic sase-1gu: grok-root phase (sase-1gu.3) landed the corrected --rules fix (directive + project AGENTS.md exactly once, sunset flag grok_rules_delivery). After-scoreboard and acceptance record attached to sase-1gu; no post-fix Grok runs observed in-window yet.

## References

- file:explicit:4df3015614b12471a4cdc48e

## Lineage

```mermaid
flowchart TD
    n0["sase-1gj: Grok SASE runs load zero instruction files since ~2026-09-10 (untrusted workspaces; agents_md_files empty) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.13.gem][1] | Check status of Grok instruction bead | 1 |
| read-by | [agent:research.13.mus][2] | E3 readiness research | 1 |
| read-by | [agent:research.3p.final][3] | Check existing Grok zero-instruction bead overlap with proposed stopgap epic | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.13.gem/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.13.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3p.final/README.md

<!-- sase:referenced-by:end -->
