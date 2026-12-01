# Bead: sase-1w3 — Live Reply-card streaming for Antigravity (agy) runs

[Bead Pages](../README.md) / sase-1w3

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ip](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ip.md) · **Assignee:** `sase-1w3.land`
**Created:** 2026-12-01 15:03:54 EST
**Plan:** [202612/agy\_reply\_card\_live\_streaming.md](https://github.com/sase-org/sase--plans/blob/main/202612/agy_reply_card_live_streaming.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/agy_reply_card_live_streaming.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/agy_reply_card_live_streaming.md

<!-- sase:links:end -->

## Description

A running agy agent, Gemini 4 Neon included, shows live progress on the Agents tab while it works: thinking summaries every few seconds and the streamed answer in the Reply card, plus live tool-call rows and token usage. Today the card says "Waiting for agent response..." until exit. The returned answer must stay clean, with no thoughts mixed in.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1w3.1](sase-1w3.1.md) | agy stream-json subprocess parser | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [sase-1w3.2](sase-1w3.2.md) | Plain-reader burst buffering fix | ✓ closed | small | 2026-12-01 | 1 | 1 |
| [sase-1w3.3](sase-1w3.3.md) | Display-only agy thinking tail | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [sase-1w3.4](sase-1w3.4.md) | agy streaming docs refresh and follow-ups | ✓ closed | small | 2026-12-01 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1w3: Live Reply-card streaming for Antigravity (agy) runs [in_progress]"]
    n1["sase-1w3.1: agy stream-json subprocess parser [closed]"]
    n2["sase-1w3.2: Plain-reader burst buffering fix [closed]"]
    n3["sase-1w3.3: Display-only agy thinking tail [closed]"]
    n4["sase-1w3.4: agy streaming docs refresh and follow-ups [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n3
    n1 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w3.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.1/README.md) | [sase-1w3.1](sase-1w3.1.md) | 1 |
| [bbugyi200.athena.sase-1w3.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.2/README.md) | [sase-1w3.2](sase-1w3.2.md) | 1 |
| [bbugyi200.athena.sase-1w3.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w3.3.md) | [sase-1w3.3](sase-1w3.3.md) | 1 |
| [bbugyi200.athena.sase-1w3.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.4/README.md) | [sase-1w3.4](sase-1w3.4.md) | 1 |
| [bbugyi200.athena.sase-1w3.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.land/README.md) | [sase-1w3](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`359628c`](https://github.com/sase-org/sase/commit/359628c4bbcbc3d377f9a1f6e9946091f40c47e6) | fix(llm\_provider): dispatch multi-line subprocess bursts without readline stall | [sase-1w3.2](sase-1w3.2.md) | 2026-12-01 16:04:46 EST |
| sase | [`034684b`](https://github.com/sase-org/sase/commit/034684b79e5c718ba165616354aed4e3fe68bd4b) | feat(agy): add stream-json subprocess parser phase for sase-1w3.1 | [sase-1w3.1](sase-1w3.1.md) | 2026-12-01 16:05:59 EST |
| sase | [`d022b4a`](https://github.com/sase-org/sase/commit/d022b4a3e5dcba63aa7daafebda1b97e3470690e) | feat(agy): add display-only thinking tail | [sase-1w3.3](sase-1w3.3.md) | 2026-12-01 16:34:56 EST |
| sase | [`5c1291d`](https://github.com/sase-org/sase/commit/5c1291d83dffdcac990ae3d994100984f97c233e) | docs(agy): document streaming artifacts and thinking | [sase-1w3.4](sase-1w3.4.md) | 2026-12-01 16:50:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w3.1][1] | Need parent epic scope | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.1/README.md

<!-- sase:referenced-by:end -->
