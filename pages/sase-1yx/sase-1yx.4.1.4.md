# Bead: sase-1yx.4.1.4 — bob-cli · claim mode, request adoption, reserved states, true run facts (dev-c)

[Bead Pages](../README.md) / [sase-1yx.4.1](sase-1yx.4.1.md) / sase-1yx.4.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) · **Assignee:** `sase-1yx.4.1.4` · **Size:** medium
**Created:** 2026-12-15 16:20:18 EST · **Closed:** 2026-12-15 22:30:42 EST
**Plan:** [202612/bob\_loop\_epic2\_dispatch.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic2_dispatch.md)

## Description

bob-claim: extend bind with --state claimed --origin dispatch --request --bead and adoption, let update write reserved states with reason, observed_at and host-attested facts, and make run facts true (dev-c).

## Notes

[2026-12-16T03:30:06Z · sase-1yx.4.1.4] DEV-CLOSE: dev-c · bob-cli bob-claim commit on base 3626fcb8 (landed by this phase finalizer) · facts now true at the bob layer: a claim records no host and no launched_at (unknown until the host reports); update -H/-M/-p correct host, model and project (empty clears); -l/-d set launched_at/ended_at from host-attested values, and an implicit ended_at is stamped only for a launched run and never overwrites an attested one; generations on dispatch notes are ordered by request, so a newer worker run is no longer treated as older (manual-bind notes keep the run comparison); review vs review_thin stays the caller choice and host_commits/host_artifacts are recorded exactly as given. Remaining part for phase harvest: actually supplying the real values (host/model/launched_at from agent_meta.json, ended_at and host_* from done.json) on every tick, for dispatch and manual-bind notes alike — close that part from harvest.

[2026-12-16T03:30:13Z · sase-1yx.4.1.4] PROPOSED FOLLOW-UP: [flake] bob-cli highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time — corroboration of the sase-1yx.4.1.1 note: failed again (name_busy "free again once the first print installs") in this phase first full lib run under parallel load, then passed alone 3/3 and in the next full just check on the same tree; unrelated to agents code.

[2026-12-16T03:30:42Z · sase-1yx.4.1.4] bob-claim landed in bob-cli on base 3626fcb8 (committed by this turn finalizer). Verified: sase tool run check (fmt + clippy + full tests) passed with exit 0 on the final tree (run e0822ca8); just docs-check passes; agents unit suite 75/75 and agents CLI suites 38/38 incl. 10 new. One earlier full run hit the known queued_names load flake (see PROPOSED FOLLOW-UP) plus a real completion-kinds gap, which I fixed. Delivered: (1) bind claim mode -s claimed -o dispatch -q REQUEST -B BEAD (only valid together, clap-enforced; -H conflicts), pinned via require_dispatch_writer before any vault read; writes origin dispatch, state claimed, request, bead, run = request, no host/launched_at, consumes the tag, links [[agents/<YYYY>/<bead>|🤖 <bead>]], raises the lane, one host-less pickup. Exact retry (any locator form) is byte-identical with changed false; a later manual bind of the same agent to the same task adopts the claimed note (adopted true, no -2 note, no second pickup, heals a missing task-line write); another request for the same task+agent, or the same request with another bead, refuses request_conflict (exit 2). A fault between the two writes then a retry converges on one note, one link, one pickup. (2) update -O dispatch (pinned) may write claimed/queued/held/needs_you/dropped; without it reserved_state stays; accepted stays reserved for everyone. Dispatch-only options -q request, -R reason (<=60 chars, inert; cleared on a state change without -R), -w observed-at, -x host-outcome, -C host-commits, -A host-artifacts require --origin. (3) True run facts: -H/-M/-p/-l/-d on any update; generations ordered by request on dispatch notes (older request entry, never regresses), run comparison only for notes without a request. (4) Seven additive v1 frontmatter keys after content, written sparsely so epic 1/manual notes stay byte-identical (v1 snapshot unchanged; claimed-note snapshot added); list/show JSON gain them; bind JSON gains adopted. needs_you callout/label now read Needs you. Docs: docs/agents.md (#claim, states, update, pin, JSON, error codes) and the regenerated CLI reference; completion kinds cover the new value args. For bridge-draft/launch-gate/harvest: pass -O dispatch -q <request> on every dispatch update.

## Dependencies

- **Depends on:** [sase-1yx.4.1.1](sase-1yx.4.1.1.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.4.1.6](sase-1yx.4.1.6.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.4.1.8](sase-1yx.4.1.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.4.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.4/README.md) | [sase-1yx.4.1.4](sase-1yx.4.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.4.1.1][1] | check sibling phase status to avoid conflicts | 1 |
| read-by | [agent:sase-1yx.4.1.11][2] | Check whether bob-claim already recorded DEV-CLOSE for dev-c | 1 |
| read-by | [agent:sase-1yx.4.1.4][3] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-1yx.4.1.6][4] | Check what bob-claim landed (frontmatter keys) to build chip facts on | 1 |
| read-by | [agent:sase-1yx.4.1.8][5] | Need notes from bridge-intake, bob-claim and bridge-ledger phases that bridge-draft builds on | 1 |
| read-by | [agent:sase-1yx.4.1.land][6] | Need the child scope and notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.11/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.6/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.8/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md

<!-- sase:referenced-by:end -->
