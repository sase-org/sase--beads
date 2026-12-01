# Bead: sase-1w3.4 — agy streaming docs refresh and follow-ups

[Bead Pages](../README.md) / [sase-1w3](README.md) / sase-1w3.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ip](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ip.md) · **Assignee:** `sase-1w3.4` · **Size:** small
**Created:** 2026-12-01 15:03:55 EST · **Closed:** 2026-12-01 16:48:43 EST
**Plan:** [202612/agy\_reply\_card\_live\_streaming.md](https://github.com/sase-org/sase--plans/blob/main/202612/agy_reply_card_live_streaming.md)

## Description

docs: replace the stale agy plain-stdout and no-stream-json claims in provider and TUI reference docs with the stream-json and thinking-tail contract, then record the out-of-scope items as PROPOSED FOLLOW-UP notes.

## Notes

[2026-12-01T21:39:06Z · sase-1w3.4] PROPOSED FOLLOW-UP: Add a provider-neutral Reply-card empty state for agents that have tool rows but no reply text yet.

[2026-12-01T21:39:12Z · sase-1w3.4] PROPOSED FOLLOW-UP: Spike Antigravity ACP support and assess whether it can fit the single-turn process model.

[2026-12-01T21:39:17Z · sase-1w3.4] PROPOSED FOLLOW-UP: Use agy --input-format stream-json for stdin prompt delivery after upstream documents the stdin message schema, lifting the argv-size guard.

[2026-12-01T21:39:23Z · sase-1w3.4] PROPOSED FOLLOW-UP: Remove the SQLite trajectory extractor after the plain-stdout fallback is no longer needed.

[2026-12-01T21:48:43Z · sase-1w3.4] Updated the agy provider and TUI references for the >=1.1.15 stream-json path, legacy fallback, usage/metadata/tool artifacts, and fail-soft display-only thinking tail. Recorded four out-of-scope follow-ups; epic-symbols had no leftovers. Verified with just fmt, sase tool run check (passed, including scoped tests and docs build/links), git diff --check, and a search for stale claims.

## Dependencies

- **Depends on:** [sase-1w3.1](sase-1w3.1.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [sase-1w3.3](sase-1w3.3.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w3.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.4/README.md) | [sase-1w3.4](sase-1w3.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`5c1291d`](https://github.com/sase-org/sase/commit/5c1291d83dffdcac990ae3d994100984f97c233e) | docs(agy): document streaming artifacts and thinking | [sase-1w3.4](sase-1w3.4.md) | 2026-12-01 16:50:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w3.4][1] | Need the phase scope, design file, and prior notes before completing the assigned phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.4/README.md

<!-- sase:referenced-by:end -->
