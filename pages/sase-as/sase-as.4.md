# Bead: sase-as.4 — Safe text-artifact fallback viewer

[Bead Pages](../README.md) / [sase-as](README.md) / sase-as.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-as.4` · **Size:** small
**Created:** 2026-07-29 10:31:11 EDT · **Closed:** 2026-07-29 10:54:56 EDT
**Plan:** [202607/artifact\_tranche\_zero\_and\_generic\_sidecar\_roles.md](https://github.com/sase-org/sase--plans/blob/main/202607/artifact_tranche_zero_and_generic_sidecar_roles.md)

## Description

text-fallback: replace the bare `cat` fallback in the artifact text viewer with a bounded, binary-detecting, control-sequence-neutralizing reader and give the `bat` branch's argument-boundary hygiene to the fallback too.

## Notes

[2026-07-29T14:54:56Z · sase-as.4] Implemented safe text dump fallback. Verified targeted artifact viewer tests passed; just _lint-symvision passed. just check passed lint but stopped in SASE validation on unrelated init skills and plan-link errors. just test reached full suite and failed only unrelated AXE PNG snapshots; targeted artifact viewer tests passed.

[2026-07-29T14:56:07Z · sase-as.4] Verified targeted artifact viewer tests passed; just _lint-symvision passed; just check reached unrelated SASE validation failures; just test failed only unrelated AXE PNG snapshots.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-as.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-as.4/README.md) | [sase-as.4](sase-as.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`02e8384`](https://github.com/sase-org/sase/commit/02e83845b1ef0fa7e173915a1a010fe27cfa047a) | fix(ace): safely dump text artifact fallback | [sase-as.4](sase-as.4.md) | 2026-07-29 10:56:58 EDT |
