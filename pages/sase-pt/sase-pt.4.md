# Bead: sase-pt.4 — Verify the published artifact and record the install blocker

[Bead Pages](../README.md) / [sase-pt](README.md) / sase-pt.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.064](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.064.md) · **Assignee:** `sase-pt.4` · **Size:** small
**Created:** 2026-08-18 10:34:49 EDT · **Closed:** 2026-08-18 12:42:21 EDT
**Plan:** [202608/research\_artifacts\_first\_release.md](https://github.com/sase-org/sase--plans/blob/main/202608/research_artifacts_first_release.md)

## Description

verify: confirm the tag, GitHub release, and PyPI files match what CI built, prove the wheel's entry points from the real PyPI artifact, and file the follow-up for the unresolvable `sase>=0.17.0` floor.

## Notes

[2026-08-18T16:38:54Z · sase-pt.4] VERIFY START: surfaces already agree on 0.2.0 (tag 253aa62, GitHub release v0.2.0, PyPI 0.2.0 wheel+sdist, master pyproject.toml 0.2.0, .release-please-manifest.json 0.2.0). Next: download the real PyPI wheel, inspect metadata/entry points in a throwaway venv with --overrides, and record the sase>=0.17.0 install blocker. PyPI sase is still 0.16.0.

[2026-08-18T16:41:32Z · sase-pt.4] VERIFIED: v0.2.0 surfaces agree. Git tag v0.2.0 = 253aa62 (same as origin/master HEAD, chore(master): release 0.2.0). GitHub release https://github.com/sase-org/sase-research-artifacts/releases/tag/v0.2.0 published 2026-08-18T16:24:57Z. pyproject.toml version=0.2.0 and .release-please-manifest.json {".":"0.2.0"} on master. PyPI 0.2.0 files: sase_research_artifacts-0.2.0-py3-none-any.whl (sha256=4bf695c94a91e7c4aba4d85ad223ec6b113a6dbba063173df07968a02ae9026e, 10606 bytes) and sase_research_artifacts-0.2.0.tar.gz (sha256=4805b16ac536dddfb2d848b54f630e6cefde229941ea53d5b15da301d75914bb). Downloaded wheel sha256 matched. Wheel Name=sase-research-artifacts Version=0.2.0 Requires-Dist sase>=0.17.0; four entry-point groups present (sase_artifact_refs/research, sase_file_hooks/research-highlights, sase_xprompts/sase_research_artifacts, sase_config/sase_research_artifacts). Old sase-research name absent. Installed the real PyPI wheel into a throwaway venv with CI-style --overrides pointing at this sase checkout; importlib.metadata confirmed the four groups and RESEARCH_REF_PROVIDER. Naive uv pip install sase-research-artifacts==0.2.0 failed: only sase<=0.16.0 is available. SASE_RELEASE_TOKEN is proven by the green Publish run 32160158404 from sase-pt.3. Phase worker did not create a task bead; follow-up is a PROPOSED FOLLOW-UP note for the land agent.

[2026-08-18T16:41:55Z · sase-pt.4] PROPOSED FOLLOW-UP: Revisit the sase>=0.17.0 floor after sase 0.17.0 ships — pip install sase-research-artifacts==0.2.0 cannot resolve because PyPI sase is still 0.16.0; README.md and docs/configuration.md already document the floor and should be updated when the host release lands.

[2026-08-18T16:42:21Z · sase-pt.4] Verified v0.2.0 end to end from PyPI: tag/GitHub release/pyproject/manifest/PyPI all 0.2.0 at 253aa62; downloaded wheel sha256 4bf695c94a91e7c4aba4d85ad223ec6b113a6dbba063173df07968a02ae9026e matched; four entry-point groups present and old sase-research name absent; naive pip install blocked by sase>=0.17.0 while PyPI sase is 0.16.0 (PROPOSED FOLLOW-UP recorded). epic-symbols: none.

## Dependencies

- **Depends on:** [sase-pt.3](sase-pt.3.md) ✓ · ⧖ 2026-08-18
