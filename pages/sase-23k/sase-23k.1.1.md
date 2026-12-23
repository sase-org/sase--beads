# Bead: sase-23k.1.1 — Ignore readings the provider takes back

[Bead Pages](../README.md) / [sase-23k.1](sase-23k.1.md) / sase-23k.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23k.plan.md) · **Assignee:** `sase-23k.1.1` · **Size:** medium
**Created:** 2026-12-22 20:35:07 EST · **Closed:** 2026-12-22 21:55:14 EST
**Plan:** [202612/usage\_trend\_forecast.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_trend_forecast.md)

## Description

false-reset: in sase-core, drop short-lived readings whose reset time moves forward and then returns, so they no longer count as resets or burn (fixes sase-23c).

## Notes

[2026-12-23T02:55:14Z · sase-23k.1.1] sase-core: new history/retraction.rs drops readings whose reset time moves forward and returns within an hour. It is applied to every raw load in query.rs (range, prior, reconstructed cycles, with 1h lookahead past the range end) and in compaction.rs. Split cycles are rejoined at read time; reset_scheduled/spike_anomaly/exhausted events that only the run explains are dropped at read time, and compaction deletes them with the run because the evidence goes too. Writer and live snapshot unchanged. Verified: sase tool run check passed in sase-core (run dab910c2c032e0dca5aa935382179ab9), including 11 new tests that compare a store with the false run to one without it across range edges and compaction cutoffs. On a copy of athena's live store: agy gemini-weekly 7d burn 149.2 -> 61.1, 36h rate 62.1 -> 3.3 %/day, reset_count 1 -> 0, cycles 2 -> 1, both false events gone; no other window changed. Early resets and sliding 0% resets still count. sase-23c is left for the land agent.

## Dependencies

- **Blocks:** [sase-23k.1.5](sase-23k.1.5.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23k.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.1/README.md) | [sase-23k.1.1](sase-23k.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@9688bd2`](https://github.com/sase-org/sase-core/commit/9688bd21d38d4882fab4dd2d9f8a828053be33a7) | fix(provider-usage): ignore readings the provider takes back | [sase-23k.1.1](sase-23k.1.1.md) | 2026-12-22 21:56:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23k.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-23k.1.3][2] | What the first phase landed | 1 |
| read-by | [agent:sase-23k.1.4][3] | Notes left by earlier phases | 1 |
| read-by | [agent:sase-23k.1.5][4] | Check what the dependency phase landed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.5/README.md

<!-- sase:referenced-by:end -->
