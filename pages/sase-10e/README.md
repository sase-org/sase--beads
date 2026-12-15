# Bead: sase-10e — Full-history agent load is ~1x source scan on warm archives: shared per-row Python decode dominates both paths

[Bead Pages](../README.md) / sase-10e

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zu.8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zu.8.land/README.md) · **Size:** large
**Created:** 2026-09-13 17:59:41 EDT · **Closed:** 2026-09-22 12:03:38 EDT

## Description

Proposed by phase bead sase-zu.8.5 (epic sase-zu.8, acceptance) as PROPOSED FOLLOW-UP note #2; filed by sase-zu.8.land on 2026-09-13. Not caused by sase-zu.8: the per-row Python decode cost predates the epic and dominates the source-scan path equally.

A single non-selective full-history Agents load is ~1x a full source scan on the warm 13k synthetic fixture (sase-zu.8.5 acceptance, master ef254fd6dc: production full history 9281 ms p50 vs source 8933 ms, 0.96x). Stage attribution shows shared per-row Python work dominates both paths: dict-to-wire conversion ~1.3 s, Agent decode ~2.0 s, agents-live field entries ~2.9 s; the epic's revalidate adds ~660 ms Rust (source reconcile plus 12,938 marker signatures).

The index still wins everywhere else (bounded first paint 88x, 10-refresh session 10.6x synthetic / 12.6x athena, athena full history 3.64x because real source scanning is slower), so this bounds only the one-shot warm full-history path.

Remediation candidates from the acceptance run: retain decoded rows keyed by marker signature, lazy decode, or skip hidden-row marker repair already covered by the source-reconcile pass (that last overlaps sase-vc's hidden-row repair work — coordinate, do not duplicate). Needs a planning pass to choose among them; retention keyed by marker signature would cross the Rust core boundary.

---

\## Bug

- **Location:** `ACE agents loader per-row decode path (dict-to-wire conversion, Agent decode, agents-live field entries) plus sase-core revalidate reconcile`

tests/perf/bench_agent_load_tiering.py warm 13k synthetic fixture on master ef254fd6dc: production full history 9281 ms p50 vs 8933 ms source scan (0.96x); stage counters attribute ~1.3 s dict-to-wire, ~2.0 s Agent decode, ~2.9 s agents-live field entries, ~660 ms Rust revalidate (12,938 marker signatures).

One-shot warm full-history loads get no speedup from the artifact index; bounded first paint (88x) and settled sessions (10.6-12.6x) are unaffected.

## Notes

[2026-09-13T22:01:01Z · sase-zu.8.land] RELATED (link write blocked: hidden plans clone holds another agent's untracked links/202609/prose_if_proc_directive_false_positive.md.json): sase-vc — one remediation candidate (skip hidden-row marker repair covered by the reconcile pass) overlaps its hidden-row repair bounding; coordinate the sase-core changes. sase-kn (closed) — prior attribution of the agents loader disk stage; prior art for a decode-retention design.

## Lineage

```mermaid
flowchart TD
    n0["sase-10e: Full-history agent load is ~1x source scan on warm archives: shared per-row Python decode dominates both paths [closed]"]
```
