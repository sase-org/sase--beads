# Bead: sase-1wh — Privileged request review does not pin agent-mutable argument files (interpreter scripts, install sources)

[Bead Pages](../README.md) / sase-1wh

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1js](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1js.md) · **Size:** large
**Created:** 2026-12-04 05:57:30 EST

## Description

\## Feature proposal

Privileged (`sase sudo request`) review pins only argv[0]. For local requests, `snapshot_executable` guards argv[0] and the reviewer sees its SHA-256, but nothing pins *files named in the arguments*. The common pattern `/usr/bin/python3 <agent-workspace>/script.py` (276 approved gate titles start with `Sudo request: /usr/bin/python3`) and `/usr/bin/install <agent-owned source> <root dest>` run whatever bytes those agent-owned files hold at execution time, not at review time. Any agent running as the same user can edit the script between Bryan's review and approval. The local runner (`sase_sudo_runner` in sase-core `crates/sase_gateway/src/sudo_runner/execution.rs`) execs argv directly, and the local manifest carries no content hashes.

Proposal: give reviewers visibility of, and optionally pinning for, agent-mutable argument files. At minimum, request creation detects argv entries that resolve to existing files the requesting user can modify (same ownership and directory-chain rule as the strengthened argv[0] guard), shows them in the review preview with their SHA-256, and adds a risk badge (for example `agent-mutable-input`). A stronger version copies those inputs into a root-owned, sealed staging directory at approval time, re-verifies their hashes there, and rewrites argv to the sealed copies. Badges are computed in sase-core (`core.risk_badges`), so this crosses the Rust boundary.

Found while diagnosing the 1jr.1 failure in the tailnet project. That agent staged a privileged request whose argv[0] was its own workspace script after `chmod 0555`. The request passed the staging check, then was rejected at host adoption after the commit finalizer's `git rebase --autostash` recreated the file as `0775`. The tale planned for that incident only hardens the argv[0] guard (ownership plus the directory chain), the gate title length, the failure reason, and the `/sase_sudo` skill text. Pinning argument files is a separate review-model change that spans sase-core risk badges and the manifest/runner contract, so it is filed here instead of widening that tale.

## Lineage

```mermaid
flowchart TD
    n0["sase-1wh: Privileged request review does not pin agent-mutable argument files (interpreter scripts, install sources) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cdx][1] | Compare other high-impact failures and distinguish bugs from design proposals | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md

<!-- sase:referenced-by:end -->
