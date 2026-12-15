# Bead: sase-ek.3 — Raise the published sase-core-rs floor

[Bead Pages](../README.md) / [sase-ek](README.md) / sase-ek.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.si](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.si/README.md) · **Assignee:** `sase-ek.3` · **Size:** small
**Created:** 2026-08-03 06:34:01 EDT · **Closed:** 2026-08-03 09:58:19 EDT
**Plan:** [202608/commit\_completion\_excludes\_sidecars.md](https://github.com/sase-org/sase--plans/blob/main/202608/commit_completion_excludes_sidecars.md)

## Description

core_floor: once the release carrying `core_kind_filter` is published, raise the `sase-core-rs` lower bound in `pyproject.toml` so an installed sase cannot silently run the unfiltered enumeration.

## Notes

[2026-08-03T11:13:21Z · sase-ek.3] Blocked: verified linked sase-core is tagged v0.17.14 with core_kind_filter, but PyPI still reports latest sase-core-rs as 0.17.13 and https://pypi.org/pypi/sase-core-rs/0.17.14/json returns 404, so the pyproject floor cannot be raised yet.

[2026-08-03T13:58:19Z · sase-ek.land] Raised the host dependency floor to sase-core-rs>=0.17.14,<0.18.0 and regenerated uv.lock to package version 0.17.14 from PyPI upload 2026-08-03T11:17Z. The approved starting-point focused run reproduced the pre-bump old-core sidecar completion failure; after just install, the focused artifact-ref/context and ACE completion-catalog tests passed 9/9, confirming sidecar completion rows are absent while explicit sidecar commit resolution still succeeds. Updated the telemetry smoke test expected minimum to 0.17.14. Full default just check ultimately passed; earlier default attempts only exposed the unrelated tracked flakes sase-e2 and sase-ct, both corroborated and passing in isolation.

## Dependencies

- **Depends on:** [sase-ek.2](sase-ek.2.md) ✓ · ⧖ 2026-08-03
