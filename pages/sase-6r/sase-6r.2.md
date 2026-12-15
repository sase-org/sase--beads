# Bead: sase-6r.2 — TTL-gate sidecar store network integration

[Bead Pages](../README.md) / [sase-6r](README.md) / sase-6r.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6r.2`
**Created:** 2026-07-18 07:26:07 EDT
**Plan:** [202607/fast\_bead\_reads.md](https://github.com/sase-org/sase--plans/blob/main/202607/fast_bead_reads.md)

## Description

'TTL-gate sidecar store network integration' section: reuse the bead-refresh integration marker to skip the synchronous fetch+rebase in ensure_sidecar_sdd_clone when the clone integrated recently.

## Notes

[2026-07-18T11:48:50Z · bryanbugyi34@gmail.com] COMMIT: 9a2ab4a53

[2026-07-30T22:03:42Z · bryanbugyi34@gmail.com] [2026-07-18T11:46:01Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Moved integration freshness helpers into the SDD layer; successful upstream integrations now mark freshness; hot sidecar pulls skip fetch/rebase within TTL except blocking mode or fresh=True. Added focused marker/gating coverage. Validation: just lint and full just test pass (18,326 passed, 7 skipped); just check reaches sase validate but is blocked by pre-existing generated memory/provider-shim drift that requires explicit approval to repair.

## Dependencies

- **Blocks:** [sase-6r.3](sase-6r.3.md) ✓ · ⧖ 2026-07-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6r.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6r.2/README.md) | [sase-6r.2](sase-6r.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0c1c875`](https://github.com/sase-org/sase/commit/0c1c875d4179c9d1a4dd5293336c8561b81677ea) | perf: gate sidecar integration with freshness TTL (sase-6r.2) | [sase-6r.2](sase-6r.2.md) | 2026-07-18 07:48:58 EDT |
