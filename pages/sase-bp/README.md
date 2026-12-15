# Bead: sase-bp — discover\_agent\_identity() can return the literal SASE\_AGENT flag value as an agent name

[Bead Pages](../README.md) / sase-bp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bp`
**Created:** 2026-07-31 08:59:01 EDT · **Closed:** 2026-07-31 09:53:08 EDT

## Description

src/sase/agent/identity.py::discover_agent_identity falls back to the SASE_AGENT env var as an agent NAME (source="SASE_AGENT"), but SASE_AGENT is a boolean flag set to "1" by the launcher (verified: SASE_AGENT=1, SASE_AGENT_NAME=q8). When SASE_AGENT_NAME is unset but SASE_AGENT is set, discover_agent_identity() returns AgentIdentity(name="1"). validate_new_agent_name("1") passes, so nothing downstream rejects it.

Impact: any caller that attributes work to identity.name can record the bogus name "1". Known callers: sase/bead/cli_crud.py handle_bead_note and handle_bead_close (note author) and sase/memory/proposals/identity.py. This also matters for pytest runs, because tests/conftest.py::_clear_agent_env_vars scrubs SASE_AGENT_* and SASE_ARTIFACTS_DIR but NOT the bare SASE_AGENT var, so an agent-launched test run leaks SASE_AGENT=1 into every test.

Proposed fix: either drop SASE_AGENT from the AgentIdentitySource fallback chain (it is a flag, not a name), or ignore it when its value is a launcher flag literal. Also consider scrubbing bare SASE_AGENT in the conftest fixture.

## Notes

[2026-07-31T13:53:08Z · sase-bp] Removed SASE_AGENT from identity-name discovery and attribution guidance, preserved marker-only agent blocking for memory proposal review, scrubbed bare SASE_AGENT in the autouse test fixture, and added regression coverage. Verified 64 focused identity, memory proposal, and bead note/close tests pass; git diff --check, Python/Markdown formatting, keep-sorted, Ruff, mypy, pyscripts, and changelog checks pass. just check stops on unrelated is_safe_bead_prefix Symvision failure now tracked by sase-c1; size and committed-plan checks pass, while sase validate external generated-skill drift is tracked by sase-c2. Full suite: 24,773 passed and 7 skipped; 53 unrelated PNG golden mismatches are tracked by sase-c5, and the remaining unrelated Spark label failure is already assigned as sase-bo.

[2026-07-31T13:54:06Z · sase-bp] Verified 64 focused identity/proposal tests pass; just check passes formatting, Ruff, mypy, script, and changelog checks before stopping on unrelated Symvision task sase-c1; full pytest recorded 24,773 passed and 7 skipped with unrelated failures tracked separately.

## Lineage

```mermaid
flowchart TD
    n0["sase-bp: discover_agent_identity() can return the literal SASE_AGENT flag value as an agent name [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bp](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bp/README.md) | [sase-bp](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`14d6622`](https://github.com/sase-org/sase/commit/14d66229a4a5cb3247d01653f74064e31b55c715) | fix(agent): ignore run marker during identity discovery | [sase-bp](README.md) | 2026-07-31 09:54:43 EDT |
