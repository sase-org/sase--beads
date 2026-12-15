# Bead: sase-1c1.12 — Make the visual-test lane green without bulk acceptance

[Bead Pages](../README.md) / [sase-1c1](README.md) / sase-1c1.12

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ti](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ti.md) · **Assignee:** `sase-1c1.12` · **Size:** medium
**Created:** 2026-09-28 07:09:39 EDT · **Closed:** 2026-10-19 08:52:12 EDT
**Plan:** [202609/master\_ci\_green\_and\_0\_18\_release.md](https://github.com/sase-org/sase--plans/blob/main/202609/master_ci_green_and_0_18_release.md)

## Description

visual-lane: reproduce just test-visual at HEAD after the TUI phases land, fix the semantic timeouts (the Config Center flags SUNSET wait, the narrow top-bar startup), and rebaseline only goldens whose drift traces to a deliberate UI commit.

## Notes

[2026-10-19T12:52:12Z · sase-1mk.9.7.land] SUPERSEDED AFTER RELEASE PROOF: Full CI 39229885153 and Master Gate 39237716543 passed, including visual-test and Python 3.12; core v0.42.1 and sase v0.18.0 are published, and fresh install verified. This retires only the old release-chain scope; independent follow-ups remain tracked. Evidence: file:explicit:9081ec33b5a3236258f4df39.

## Dependencies

- **Blocks:** [sase-1c1.13](sase-1c1.13.md) ✓ · ⧖ 2026-09-28
- **Depends on:** [sase-1c1.5](sase-1c1.5.md) ✓ · ⧖ 2026-09-28
- **Depends on:** [sase-1c1.6](sase-1c1.6.md) ✓ · ⧖ 2026-09-28
- **Depends on:** [sase-1c1.7](sase-1c1.7.md) ✓ · ⧖ 2026-09-28
- **Depends on:** [sase-1c1.8](sase-1c1.8.md) ✓ · ⧖ 2026-09-28

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.34.grk][1] | Need memory-history epic and remaining green-CI phases that currently keep master red | 1 |
| read-by | [agent:sase-1c1.7--1][2] | Check whether the suite timeout already has an existing epic follow-up owner | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1c1.7.md

<!-- sase:referenced-by:end -->
