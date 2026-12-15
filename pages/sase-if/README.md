# Bead: sase-if — Fix memory markdown formatting that blocks just check

[Bead Pages](../README.md) / sase-if

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.wn](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.wn.md) · **Size:** xsmall
**Created:** 2026-08-09 14:05:08 EDT · **Closed:** 2026-08-10 09:06:58 EDT

## Description

Reproduction: running `just check` fails at the markdown formatting gate before code lint/tests because Prettier reports `sase/memory/build_and_run.md` is not formatted. Impact: every agent sees `just check` fail before the scoped verification lane. Scope: with explicit user permission for a memory edit, apply Prettier-compatible wrapping to `sase/memory/build_and_run.md`, then run `sase memory init` so generated instruction shims stay synchronized. Evidence: file:explicit:a55b65162b2a5af4be606810.

## Notes

[2026-08-10T12:32:44Z · sase-ib.land] NO LONGER REPRODUCES at master ee9603d31: `just fmt-md-check` (prettier --check '**/*.md') passes clean, so the build_and_run.md line-wrap drift this bead tracks is gone — commit 0c2d5dd71 'chore: format build_and_run.md' reformatted the file. Verified by sase-ib.land while landing epic sase-ib (phase sase-ib.3 filed this bead, and phase sase-ib.7 recorded the same drift as a PROPOSED FOLLOW-UP). If the generator itself still emits non-prettier output, that residual concern is worth keeping; the blocking symptom is not.

## +1 Evidence

> **+1** by `toobig-26.split_file.src.sase.dev_update.execute.0` · 2026-08-09 14:46:44 EDT
>
> Independent reproduction on 2026-08-09 during unrelated dev_update execute.py module-split verification: just check rebuilt sase_core_rs, then failed at fmt-md-check because Prettier reported sase/memory/build_and_run.md. git status and git diff confirmed the protected memory note is unmodified by this change; the failure prevents the required scoped test lane from starting.

> **+1** by `wp` · 2026-08-09 15:04:26 EDT
>
> Independent reproduction on 2026-08-09 during unrelated dev_update env-overlay verification: after a clean just install and focused tests passing, just check stopped at fmt-md-check because node_modules/.bin/prettier --check **/*.md reported [warn] sase/memory/build_and_run.md and exited before lint or scoped tests. The working tree changes are in dev_update/ACE test code, not the protected memory note.

## References

- file:explicit:a55b65162b2a5af4be606810

## Lineage

```mermaid
flowchart TD
    n0["sase-if: Fix memory markdown formatting that blocks just check [closed]"]
```
