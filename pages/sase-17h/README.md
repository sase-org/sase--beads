# Bead: sase-17h — sase agent-cli update muse: smoke-test that --enable-shell-tool is still accepted and yields a synchronous shell tool

[Bead Pages](../README.md) / sase-17h

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-177.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-177.land/README.md) · **Size:** medium
**Created:** 2026-09-23 19:22:18 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-178][1] | Smoke test evidence feeds the muse_synchronous_shell removal gate |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-178/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-177.4 (epic sase-177; plan "Follow-ups" item 4). Epic sase-177
made SASE launch `muse exec` with `--enable-shell-tool` (flag muse_synchronous_shell,
default on; src/sase/llm_provider/muse.py). If a Muse release drops or changes that
flag, every Muse run fails with exit 2, or worse, silently regains managed `bash` with
its invisible post-turn wake.

In `sase agent-cli update muse`, after updating, smoke-test that `--enable-shell-tool`
is still accepted and still yields a synchronous `shell` tool with no managed `bash`
(for example via a tiny `muse exec --json` run or a tool-listing probe), and fail loudly
otherwise, pointing at `sase flag disable muse_synchronous_shell` as the rollback. This
also feeds the sase-178 removal gate ("no Muse release has dropped or changed
--enable-shell-tool").

---

\## Feature proposal

Proposed by phase sase-177.4 (epic sase-177; plan "Follow-ups" item 4). Epic sase-177
made SASE launch `muse exec` with `--enable-shell-tool` (flag muse_synchronous_shell,
default on; src/sase/llm_provider/muse.py). If a Muse release drops or changes that
flag, every Muse run fails with exit 2, or worse, silently regains managed `bash` with
its invisible post-turn wake.

In `sase agent-cli update muse`, after updating, smoke-test that `--enable-shell-tool`
is still accepted and still yields a synchronous `shell` tool with no managed `bash`
(for example via a tiny `muse exec --json` run or a tool-listing probe), and fail loudly
otherwise, pointing at `sase flag disable muse_synchronous_shell` as the rollback. This
also feeds the sase-178 removal gate ("no Muse release has dropped or changed
--enable-shell-tool").


Epic sase-177 shipped the prompt-level and adapter-level fix; the plan explicitly lists this as a post-landing follow-up, not a phase.

## Lineage

```mermaid
flowchart TD
    n0["sase-17h: sase agent-cli update muse: smoke-test that --enable-shell-tool is still accepted and yields a synchronous shell tool [ready]"]
```
