# Bead: sase-1it — Trusted machine artifact-link outbox entries never drain: 8.5k always-eligible derived edge-puts queued since 2026-09-09

[Bead Pages](../README.md) / sase-1it

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1h8.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1h8.land.md) · **Size:** large
**Created:** 2026-10-09 06:01:52 EDT · **Closed:** 2026-10-26 13:49:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1h8.2][1] | sase-1h8.2 made outbox appends constant-cost and measured the backlog composition |
| related | [bead:sase-1vo][2] | closed derived-edge drain; remaining cost is per-agent observation rows |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1h8/sase-1h8.2.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vo/README.md

<!-- sase:links:end -->

## Description

Trusted machine artifact-link outbox entries keep accumulating in the project
outbox even though they are always drain-eligible, so the outbox only grows.

Proposed by phase bead sase-1h8.2 (PROPOSED FOLLOW-UP note #3, 2026-10-06), routed
here by the sase-1h8 land agent. sase-1h8.2 removed the per-append full-outbox scan,
so a large outbox no longer costs ~2.9 s per audited read, but the backlog itself was
out of that phase's scope ("do not change drain eligibility, release-evidence rules or
retention").

Evidence:
- 2026-10-06 (sase-1h8.2 note #1): gh_sase-org__sase outbox held 11,446 lines / 7.8 MB:
  6,985 edge-put entries from `sase.artifact-link-derived` (trusted machine events,
  always eligible), 186 alias entries from `sase.artifact-link-renames` (trusted), and
  4,275 observation entries from 998 agents (need per-run release evidence). No
  `artifact-link-outbox-dropped.jsonl` existed, so stale-terminal drops never fired.
- 2026-10-09 (sase-1h8 land agent, read-only count of
  `~/.sase/projects/gh_sase-org__sase/artifact-link-outbox.jsonl`): 13,496 lines /
  9.2 MB, of which 8,545 are `sase.artifact-link-derived` entries. The oldest queued
  entries date from 2026-09-09.
- sase-1h8.2's reading: the drain paths do run (commit workflow, derivation
  self-drain, the artifact-link backfill chop), so the backlog looks publish-side
  (machine writability or push), not a drain path that never runs.

Root cause is not yet known. Find why eligible trusted machine entries are not removed
after publication (or are never published), fix that path, and confirm that the
derived edge-put/alias backlog drains on athena.

---

\## Bug

- **Location:** `~/.sase/projects/<project>/artifact-link-outbox.jsonl; artifact-link outbox drain/publication (src/sase/sdd/_artifact_link_outbox_io.py, commit workflow drain, scripts/sase_chop_artifact_link_backfill.py)`

python3 -c "import json,collections; c=collections.Counter(json.loads(l).get('agent_name') for l in open('$HOME/.sase/projects/gh_sase-org__sase/artifact-link-outbox.jsonl')); print(c.most_common(3))"
\# 2026-10-09: sase.artifact-link-derived = 8,545 of 13,496 lines (6,985 of 11,446 on 2026-10-06)


The outbox grows without bound (7.8 MB to 9.2 MB in three days), and derived artifact
links that are eligible to publish may never reach the shared link store. Every drain
pass also re-reads a larger file.

## Notes

[2026-10-26T17:49:16Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Live check of ~/.sase/projects/gh_sase-org__sase/artifact-link-outbox.jsonl: 0 of 9,031 lines are sase.artifact-link-derived/sase.artifact-link-renames entries (8,545 derived on 2026-10-09) and the file shrank from 9.2 MB to 5.9 MB; outbox drain was reworked around 40c47cf6cd/1a69c8947d (2026-10-20). Remaining lines are per-agent observation entries, which are a different backlog.

## Lineage

```mermaid
flowchart TD
    n0["sase-1it: Trusted machine artifact-link outbox entries never drain: 8.5k always-eligible derived edge-puts queued since 2026-09-09 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1hb--code][1] | Need whether closed outbox-drain bead already tracks the 8.3k retained-row cost | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1hb.md

<!-- sase:referenced-by:end -->
