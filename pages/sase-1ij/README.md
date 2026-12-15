# Bead: sase-1ij — Remove the private just install forwarding alias from the four plugin repos after one release

[Bead Pages](../README.md) / sase-1ij

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ig.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ig.land.md) · **Size:** small
**Created:** 2026-10-09 02:35:42 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ig.7][1] | Phase that added the four private install aliases and proposed their removal |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ig/sase-1ig.7.md

<!-- sase:links:end -->

## Description

Proposed by sase-1ig.7 (PROPOSED FOLLOW-UP), triaged by the sase-1ig land agent.

---

\## Feature proposal

Remove the deprecated `[private] install` forwarding alias from the Justfiles of sase-github, sase-telegram, sase-research-artifacts, and sase-listen once each repo has shipped one release that includes its `install-venv` rename.

Each alias sits under the comment "Private alias kept for one release; remove after the next release." It prints "`just install` is now `just install-venv`" to stderr and then runs `just install-venv`. They were added by sase-1ig.7 in these commits:
- sase-github 69e1b0a, already released in 0.2.21
- sase-telegram 7f5a4b1, already released in 0.4.28
- sase-research-artifacts 555a0ad, release PR 0.3.1 pending as of 2026-10-09
- sase-listen 1b82d27, release PR 0.1.2 pending as of 2026-10-09

For each repo that has released, delete the alias recipe and its comment, and remove the alias test (sase-telegram tests/test_justfile.py:204 dry-runs `install`). Then grep the repo for any remaining `just install` caller (CI `run:` steps, AGENTS.md/CLAUDE.md, README, CONTRIBUTING) and run that repo's check lane. Leave `install-source-sase` untouched.


The sase-1ig plan made alias removal "after one release" each plugin repo's own follow-up. It cannot happen inside sase-1ig, because two of the four repos have not released the rename yet.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ij: Remove the private just install forwarding alias from the four plugin repos after one release [ready]"]
```
