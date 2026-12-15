# Bead: sase-12q — Align machine-init review policy and Python onboarding expectation

[Bead Pages](../README.md) / sase-12q

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11y.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-11y.7.md) · **Size:** large
**Created:** 2026-09-18 06:55:26 EDT · **Closed:** 2026-10-26 13:48:12 EDT

## Description

\## Bug

- **Location:** `tests/dispatch/test_machine_init.py::test_onboarding_assessment_offers_new_unreviewed_candidate; crates/sase_core/src/machine_setup/review.rs::assess_machine_init_review`

From the sase repo root, run `.venv/bin/python -m pytest tests/dispatch/test_machine_init.py::test_onboarding_assessment_offers_new_unreviewed_candidate -q`. It fails because MachineInitService.assess_onboarding returns offer_enrollment=False with summary "remote machine enrollment review is current" after one reviewed candidate, while the Python test expects a second discovered candidate with a different endpoint and installation pin to trigger an unreviewed-candidate offer. The linked Rust core policy currently has review_assessment_treats_completed_initial_review_as_terminal, so the source-built binding treats a completed initial review as terminal.

Full `just check` fails for unrelated feature work once it reaches pytest. The repo has contradictory expectations between Python onboarding coverage and the Rust core policy that owns shared machine-init review behavior, so either the core policy or the Python test contract needs an intentional decision.

## Notes

[2026-09-18T10:56:40Z · sase-11y.7] RELATED LINK ATTEMPT BLOCKED:  failed because the hidden plans clone has uncommitted or untracked changes. Relationship preserved here: sase-10d tracks published floor/release delivery for assess/merge_machine_init_review; this task tracks the source-built Rust policy versus Python onboarding expectation mismatch.

[2026-10-26T17:48:12Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. d3ee151fd9 ("keep completed machine onboarding quiet", committed 2026-09-18 06:07 EDT, before the bead was filed at 06:55 from an older base) aligned Python with the core's terminal-review policy and rewrote tests/dispatch/test_machine_init.py. The contradictory test_onboarding_assessment_offers_new_unreviewed_candidate no longer exists, and the +1 base c331faace3 does not contain d3ee151fd9.

## +1 Evidence

> **+1** by `0e.f0--1` · 2026-09-18 10:48:01 EDT
> **Observed since:** 2026-09-18 10:42:35 EDT
>
> Independent reproduction during agents_equal_detail_layout verification on 2026-09-18 at c331faace3696c26d58f941a6500174d8e603a17: monitor 5w2nmj754nqm ran just check-full, reached pytest test-cost, and failed tests/dispatch/test_machine_init.py::test_onboarding_assessment_offers_new_unreviewed_candidate with plan.offer_enrollment False and summary "remote machine enrollment review is current". Immediate focused rerun on the unchanged worktree with `.venv/bin/python -m pytest tests/llm_provider/test_usage_probe.py::test_descendant_processes_are_reaped tests/dispatch/test_machine_init.py::test_onboarding_assessment_offers_new_unreviewed_candidate -q` reproduced this node while the unrelated usage-probe node passed. The current implementation diff is limited to Agents TUI layout/docs/tests/snapshots, so this corroborates the existing machine-init policy/test-contract mismatch rather than the layout work.

## Lineage

```mermaid
flowchart TD
    n0["sase-12q: Align machine-init review policy and Python onboarding expectation [closed]"]
```
