# Bead: sase-1c9 — Glossary strands agent-data-deck, llm-calls, and tool-run predate the shipped ToolRun TUI surfaces (⚒ Runs card, chips, Admin Tools tab)

[Bead Pages](../README.md) / sase-1c9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1bt.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1bt.land.md) · **Size:** small
**Created:** 2026-09-28 14:32:29 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1dj][1] | Glossary strands describing the ToolRun TUI surfaces (Runs card, chips, Tools tab) this feature extends |
| related | [bead:sase-1dk][2] | Also edits the glossary:tool-run strand (for TUI surfaces); coordinate so both edits land |
| related | [bead:sase-1kc][3] | Both edit glossary:agent-data-deck (ToolRun surfaces vs the new RECORD deck); apply together to avoid conflicting rewrites |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1dj/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1dk/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1kc/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1bt.13 (docs phase of epic sase-1bt), PROPOSED FOLLOW-UP #1; triaged by sase-1bt.land. The epic plan forbade memory edits, so the ready-to-apply text was recorded instead. The ToolRun TUI surfaces have now shipped (row/header chips, Tools deck ⚒ Runs card, Admin Center Tools tab 7), and these strands are stale as of master 916156f887:

1. `glossary/agent-data-deck.md`: change "Tools (the LLM Calls card)" to "Tools (the ⚒ Runs card first, then LLM Calls)".
2. `glossary/llm-calls.md`: replace "named SASE tools and future ToolRuns are separate control-plane concepts" with "ToolRuns surface on the sibling ⚒ Runs card, which LLM Calls rows link to (verdict suffix + jump) instead of copying".
3. `glossary/tool-run.md`: append "In the TUI a run surfaces as a live-only ⚒ row chip on its owner node, a header chip plus Tool runs field on the selection, a ⚒ Runs block (waterfall, triage, log tail) on the Tools deck, and project-wide in Admin Center Tools (tab 7); the TUI never reconciles."
4. Optional new strand `glossary/verdict-bucket.md` (Verdict Bucket): "Bucket is the core-computed ToolRun outcome word (running, pass, new_failures, known_only, undetermined, stopped, killed, lost) rendered as glyph+word+color on every surface; silent is TUI-derived (no sample for 60s), never a core state." Prefer folding this into `glossary/triage-verdict.md` or `glossary/tool-run.md` over a new strand if that keeps the glossary smaller.

Run `sase memory init` after editing. Closing requires explicit user permission.

---

\## Memory update

- **Path:** `glossary/agent-data-deck.md, glossary/llm-calls.md, glossary/tool-run.md`

Proposed by sase-1bt.13 (docs phase of epic sase-1bt), PROPOSED FOLLOW-UP #1; triaged by sase-1bt.land. The epic plan forbade memory edits, so the ready-to-apply text was recorded instead. The ToolRun TUI surfaces have now shipped (row/header chips, Tools deck ⚒ Runs card, Admin Center Tools tab 7), and these strands are stale as of master 916156f887:

1. `glossary/agent-data-deck.md`: change "Tools (the LLM Calls card)" to "Tools (the ⚒ Runs card first, then LLM Calls)".
2. `glossary/llm-calls.md`: replace "named SASE tools and future ToolRuns are separate control-plane concepts" with "ToolRuns surface on the sibling ⚒ Runs card, which LLM Calls rows link to (verdict suffix + jump) instead of copying".
3. `glossary/tool-run.md`: append "In the TUI a run surfaces as a live-only ⚒ row chip on its owner node, a header chip plus Tool runs field on the selection, a ⚒ Runs block (waterfall, triage, log tail) on the Tools deck, and project-wide in Admin Center Tools (tab 7); the TUI never reconciles."
4. Optional new strand `glossary/verdict-bucket.md` (Verdict Bucket): "Bucket is the core-computed ToolRun outcome word (running, pass, new_failures, known_only, undetermined, stopped, killed, lost) rendered as glyph+word+color on every surface; silent is TUI-derived (no sample for 60s), never a core state." Prefer folding this into `glossary/triage-verdict.md` or `glossary/tool-run.md` over a new strand if that keeps the glossary smaller.

Run `sase memory init` after editing. Closing requires explicit user permission.

## Lineage

```mermaid
flowchart TD
    n0["sase-1c9: Glossary strands agent-data-deck, llm-calls, and tool-run predate the shipped ToolRun TUI surfaces (⚒ Runs card, chips, Admin Tools tab) [ready]"]
```
