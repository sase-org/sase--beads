# Bead: sase-1c1.14 — Release sase 0.18.0 to PyPI through ci\_watch

[Bead Pages](../README.md) / [sase-1c1](README.md) / sase-1c1.14

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ti](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ti.md) · **Assignee:** `sase-1c1.14` · **Size:** small
**Created:** 2026-09-28 07:09:42 EDT · **Closed:** 2026-10-19 08:52:12 EDT
**Plan:** [202609/master\_ci\_green\_and\_0\_18\_release.md](https://github.com/sase-org/sase--plans/blob/main/202609/master_ci_green_and_0_18_release.md)

## Description

release: dispatch Publish so #299 ratchets to sase-core-rs>=0.36.0,<0.37.0, get the floor smoke green, let ci_watch merge #299 (or take the bounded one-time bypass), cut the release, and verify 0.18.0 from a clean venv.

## Notes

[2026-10-19T12:52:12Z · sase-1mk.9.7.land] SUPERSEDED AFTER RELEASE PROOF: Full CI 39229885153 and Master Gate 39237716543 passed, including visual-test and Python 3.12; core v0.42.1 and sase v0.18.0 are published, and fresh install verified. This retires only the old release-chain scope; independent follow-ups remain tracked. Evidence: file:explicit:9081ec33b5a3236258f4df39.

## Dependencies

- **Depends on:** [sase-1c1.13](sase-1c1.13.md) ✓ · ⧖ 2026-09-28
- **Depends on:** [sase-1c1.2](sase-1c1.2.md) ✓ · ⧖ 2026-09-28
