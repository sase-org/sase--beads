# Bead: sase-274 — Ship the second frozen-commit release with tools/release\_cut

[Bead Pages](../README.md) / sase-274

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-264.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-264.1.land/README.md) · **Size:** medium
**Created:** 2026-12-29 04:24:22 EST

## Description

State on 2026-12-29 (sase-264.1.land):

- PR 327 proposes 0.20.1, and its notes start right after the frozen base 314a642d83.
- `.venv/bin/python tools/release_cut plan` is blocked by CORE_LAG: core pin 5fecd1333b is not in a published sase-core-rs (newest is 0.47.4). For the same reason the metadata job in publish.yml is red and uv.lock on the PR branch still says 0.20.0. A sase-core release clears both. Never merge PR 327.

Done when:

1. The new version is on PyPI, and `release_cut proof` wrote the evidence file attached here.
2. `release_cut copy-back` landed on master and `last-release-sha` moved to the new frozen base.
3. Every commit between the two frozen bases is in the notes once. Expect two repeats in 0.20.1: c3bc6d61d4 and cb5a3708e2 were picked into 0.20.0, so they show up again (sase-264.1.5 note 2).
4. Anything the runbook or the script got wrong is fixed.

A second release also lets two things be reconsidered, both in decisions:frozen-commit-releases and the runbook: the human approval of every publish, and treating the steward as a watcher only. The nightly release agent that Bryan likes waits for this release too.

---

\## Feature proposal

Ship the next sase release with `tools/release_cut`, about a week after 0.20.0 (2026-12-28), and check that the release notes list every new commit exactly once. Follow docs/contribute/release-train.md; Bryan approves the freeze and the publish through gates.


Plan plan:202612/release_train_frozen_commit.md keeps it separate so that sase-264 does not wait a week. sase-264.1 shipped 0.20.0 by hand and then scripted it, so no release has gone through the script yet.

## Lineage

```mermaid
flowchart TD
    n0["sase-274: Ship the second frozen-commit release with tools/release_cut [open]"]
```
