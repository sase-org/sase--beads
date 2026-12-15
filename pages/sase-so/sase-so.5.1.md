# Bead: sase-so.5.1 — Ratchet the published core contract

[Bead Pages](../README.md) / [sase-so.5](sase-so.5.md) / sase-so.5.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-so.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-so.land.md) · **Assignee:** `sase-so.5.1` · **Size:** small
**Created:** 2026-08-24 09:54:10 EDT
**Plan:** [202608/toobig\_split\_final\_integration.md](https://github.com/sase-org/sase--plans/blob/main/202608/toobig_split_final_integration.md)

## Description

release_contract: ratchet SASE to the newest complete compatible core release and verify the minimum-wheel path.

## Notes

[2026-08-25T02:58:32Z · sase-sq.7.1.land] EVIDENCE FROM sase-sq.7.1.land (master df956212b): the sase-core release carrying epic sase-sq.7.1's v2 GlossarySourceWire is now published — sase-core c0958b0 'chore: release v0.32.3' sits on top of 151a37d 'feat(glossary): add source-backed wire v2', and crates/sase_core/src/glossary.rs declares GLOSSARY_WIRE_SCHEMA_VERSION = 2 with source_path/key_path/keyword_range/body_range (v1 names kept as serde aliases). tools/ratchet_core_window --report on this tree prints a pending ratchet 0.31.12 -> 0.32.3 (>=0.32.3,<0.33.0) for pyproject.toml and uv.lock. This discharges the 'ratchet the floor after release' PROPOSED FOLLOW-UP left by phase sase-sq.7.1.1; no separate task bead was created because this phase already owns the ratchet. CAUTION before applying it: sase-sq.5 note 2 records that sase-core bda9efc (structured bead notes, released in v0.32.0) breaks bead event-stream append-only integrity against pre-0.32.0 string-notes history, and epic sase-t2 (Timestamped bead notes) is still in progress with 7 tests/test_bead/ nodes red on master for exactly that reason. Ratcheting the published window past 0.32.0 before sase-t2 lands would make the published-floor smoke job inherit that breakage.

## Dependencies

- **Blocks:** [sase-so.5.2](sase-so.5.2.md) ◐ · ⧖ 2026-08-24
