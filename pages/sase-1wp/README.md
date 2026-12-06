# Bead: sase-1wp — Stop hijack recovery from killing slow-booting successors

[Bead Pages](../README.md) / sase-1wp

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kh](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1kh.md) · **Assignee:** `sase-1wp.land`
**Created:** 2026-12-06 08:40:51 EST · **Closed:** 2026-12-06 10:56:05 EST
**Plan:** [202612/hijack\_recovery\_ack\_timeout.md](https://github.com/sase-org/sase--plans/blob/main/202612/hijack_recovery_ack_timeout.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/hijack_recovery_ack_timeout.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/hijack_recovery_ack_timeout.md

<!-- sase:links:end -->

## Description

Escalate, Continue, Instruct, and Rerun on a hijacked agent settle reliably even when the successor's runner bootstrap takes longer than 20 s. A recovery whose successor dies before acknowledging never stays stuck in RECOVERING…; it returns to held with its workspace custody restored, including the bob-cli-us.1--3 record that is stuck today.

## Notes

[2026-12-06T15:35:02Z · sase-1wp.land] LANDING REVIEW / FOLLOW-UP TRIAGE: Read the epic and every note on phases sase-1wp.1, sase-1wp.2, and sase-1wp.3. There are no PROPOSED FOLLOW-UP entries, so there are no outside-epic proposals to file, corroborate, attach, or decline. Bootstrap performance remains the already-scoped-out sase-1wo; no new task is warranted. Reviewed sase commits eba5c7852a and badb8b2a14 and core commit 1958d256; the core pin is exactly 1958d256. Confirmed the 180-second decision, Rust-owned reconciliation, and check-only verification policy. Reviewed intervening b4780582fb (artifact-viewer error handling): no recovery integration or conflict. origin/master matched badb8b2a14. The 17 ack-wait/vacated tests passed. Core check bb75c1014891507a8f5f499eef2592b5 passed, and all three changed-file hashes match this checkout. epic-symbols is empty; this epic has no parent. LANDING BLOCKER: _successor_kind excludes successors with any done.json outcome from the new vacated branch. A dead resolver, old resolving record, terminal launched admission, absent ack, dead successor, and empty held workspace yield vacated/return_to_held without done.json but completed/retain_with_error(code=uncertain) after adding done.json with outcome=failed. run_agent_runner.main records bootstrap exceptions through record_runner_error/write_error_done_marker before strict bootstrap ack. A pre-ack failed successor can therefore remain RECOVERING indefinitely. This is uncompleted epic scope, not a follow-up task. A small tale will repair classification, add regression coverage, recheck drift, and finish this epic closeout itself.

[2026-12-06T15:56:05Z · sase-1wp.land] Verified all three phase scopes, notes, commits, the selected 180-second wait, and the pinned Rust vacated outcome (1958d256). Fixed and regression-tested failed pre-ack successors with done markers: terminal-launched/absent-ack branch no longer bypassed by failed done.json; Rust returns return_to_held/successor_vacated; custody restored and pinned to predecessor, prepared descriptor removed. Confirmed conservative live-owner/ack guards (live stays live, foreign stays uncertain, invalid ack stays completed/retain, unreadable claims stay uncertain, custody failure retains). Reviewed post-epic drift: origin/master matches badb8b2a14, no new base commits, pin unchanged. sase tool run check passed (all 20 stages green). No proposed follow-ups were present; bootstrap performance remains the existing out-of-scope sase-1wo. No epic-symbol entries remain.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1wp.1](sase-1wp.1.md) | Liveness-aware successor confirmation in the recovery executor | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [sase-1wp.2](sase-1wp.2.md) | Rust reconcile outcome for a vacated successor | ✓ closed | small | 2026-12-06 | 1 | 1 |
| [sase-1wp.3](sase-1wp.3.md) | Observe vacated successors and restore custody on reconcile | ✓ closed | medium | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1wp: Stop hijack recovery from killing slow-booting successors [closed]"]
    n1["sase-1wp.1: Liveness-aware successor confirmation in the recovery executor [closed]"]
    n2["sase-1wp.2: Rust reconcile outcome for a vacated successor [closed]"]
    n3["sase-1wp.3: Observe vacated successors and restore custody on reconcile [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wp.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wp.1/README.md) | [sase-1wp.1](sase-1wp.1.md) | 1 |
| [bbugyi200.athena.sase-1wp.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wp.2.md) | [sase-1wp.2](sase-1wp.2.md) | 1 |
| [bbugyi200.athena.sase-1wp.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wp.3/README.md) | [sase-1wp.3](sase-1wp.3.md) | 1 |
| [bbugyi200.athena.sase-1wp.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wp.land.md) | [sase-1wp](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@1958d25`](https://github.com/sase-org/sase-core/commit/1958d256e923a12512d1638fe47be33b0c537c1c) | feat(agent-hijack): add vacated successor kind returning to held | [sase-1wp.2](sase-1wp.2.md) | 2026-12-06 09:01:05 EST |
| sase | [`eba5c78`](https://github.com/sase-org/sase/commit/eba5c7852a69111c0d243905e7515b618b6abd77) | feat(hijack): add liveness-aware successor ack-wait with retain on ceiling | [sase-1wp.1](sase-1wp.1.md) | 2026-12-06 09:06:56 EST |
| sase | [`badb8b2`](https://github.com/sase-org/sase/commit/badb8b2a142f66a1112bc94f6dd284fd12ed85ee) | feat(hijack): restore custody for vacated successors | [sase-1wp.3](sase-1wp.3.md) | 2026-12-06 10:29:44 EST |
| sase | [`75a18e7`](https://github.com/sase-org/sase/commit/75a18e79cd97baad580f8b9a3704eb9e07eeda53) | fix(hijack): return failed pre-ack successors to held with custody restored | [sase-1wp](README.md) | 2026-12-06 10:58:41 EST |
| sase--plans | [`sase--plans@b435f6d`](https://github.com/sase-org/sase--plans/commit/b435f6dd16922735e65ccf83f56a95f43d1638bc) | docs(plans): mark hijack recovery epic and closeout tale done | [sase-1wp](README.md) | 2026-12-06 10:59:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wp.1][1] | Need epic scope and plan context | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wp.1/README.md

<!-- sase:referenced-by:end -->
