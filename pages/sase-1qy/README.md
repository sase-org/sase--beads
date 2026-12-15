# Bead: sase-1qy — Referenced By backlog unconverted and one cites event pending after installed re-prove

[Bead Pages](../README.md) / sase-1qy

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1pt.9.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pt.9.land.md) · **Size:** medium
**Created:** 2026-11-02 16:34:24 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1qx][1] | sibling measured residuals from the same sase-1pt.9 installed re-prove (73 runs) |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1qx/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `~/.sase/projects/gh_sase-org__sase/referenced-by-outbox.json` (77 quarantined legacy rows) and `~/.sase/projects/gh_sase-org__sase/artifact-link-outbox.jsonl` (1 pending cites event for run 20261031114701).

Repro: `python3 -c` counts — live referenced-by-outbox holds 77 items, all quarantined, 0 active, byte-identical IDs to the install snapshot `installed-reprove/initial-referenced-by-outbox.json` (max updated_at 2026-09-18, before the Oct-30 install), so no conversion to migrated cites events and no acknowledgment happened on the installed publisher. Live agents-publication-outbox holds 3548 rows (3545 quarantined non-terminal, up from 3531 at install). Separately, artifact-link-outbox.jsonl still carries one `prompt_ref` cites observation (agent 16n, run 20261031114701, target plan:202610/glossary_preview_authored_links.md, created 2026-10-31); a release-evidence row exists for run 20261031114701 under agent 16n--code, so the drain state is ambiguous. Per-run audit of the 73 sampled runs (`/tmp/audit_reprove.py` with corrected agents-dir prompt check): 73/73 committed with push ok and publication ok, 73/73 background branch, 73/73 prompt archives present under `agents/bbugyi200.athena.<agent>/`, 73/73 hood pages present (71 terminal completed/failed, 2 waiting — the two waiting are the sase-1qh.7-owned stuck research rows, routed to sase-1qh by note, not filed here).

The 77 refby rows' last_error values cite SDD protection (`hidden clone has uncommitted or untracked changes; preserving .../repos/plans`), i.e. conversion appears protection-gated, not attempted-and-failed. Proposed by bead sase-1pt.9.

- **Impact:** 77 legacy Referenced By requests sit quarantined instead of replayed as cites link events (convert_backlog=yes branch unobserved in production); one new cites event has been pending ~2 days. Neither blocks new work (0 active refby rows; 72/73 sampled hood obligations met), but the backlog never converts and the pending cites event may never drain.

---

\## Bug

- **Location:** `referenced-by-outbox.json + artifact-link-outbox.jsonl (gh_sase-org__sase project)`

Count quarantined refby rows vs install snapshot; grep artifact-link-outbox.jsonl for run 20261031114701; see task description

77 legacy requests never replayed as cites; one new cites event possibly stuck; no new work blocked

## Lineage

```mermaid
flowchart TD
    n0["sase-1qy: Referenced By backlog unconverted and one cites event pending after installed re-prove [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.39.grk][1] | Cite epic and phase evidence for async publication and live errors | 2 |
| read-by | [agent:research.4a.mus][2] | research next-7 ranking: candidate detail | 1 |
| read-by | [agent:research.8p.cld][3] | Audit open artifact-link defects for blog disclaimer evidence | 1 |
| read-by | [agent:sase-1wv.land][4] | Need the candidate report for plan Referenced By docs follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.39.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.8p.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wv.land/README.md

<!-- sase:referenced-by:end -->
