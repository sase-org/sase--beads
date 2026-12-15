# Bead: sase-1ej — sase-listen apollo rollout unfinished: Gemini free-tier quota blocks the first real edition and auditions; Funnel feed exposure never proposed

[Bead Pages](../README.md) / sase-1ej

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1e3.land` · **Size:** small
**Created:** 2026-10-01 19:29:22 EDT · **Closed:** 2026-10-26 13:49:02 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1eh][1] | Rollout should switch apollo to the PyPI install once sase-listen publishes |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1eh/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1e3.12 (PROPOSED FOLLOW-UP #5 and #6); triaged by the sase-1e3 land agent on 2026-10-01.

The rollout phase proved one live Charon clip and rendered and published a full tone-engine episode. Two items from the epic plan's end-to-end verification are still open. Both are blocked outside the epic's code.

1. **No real Gemini edition yet.** The `pass gemini_cli_api_key` key is free tier, which allows 10 synthesis requests per day. The Kore, Iapetus, and Sadaltager auditions and the full Gemini edition of the commute-audio report all hit 429. The chunk cache already holds 8 chunks. Resume with:
   `sase-listen render <research-checkout>/202610/commute_audio_from_markdown/commute_audio_from_markdown_narration.md -n gemini`
   (research checkout: `sase repo path research --ensure`). Then run `sase-listen audition --voices Kore,Iapetus,Sadaltager`, which works once the sase-1e3 landing tale's CLI rebuild is installed. Register the MP3s with `sase artifact create`, so they reach Telegram through sendAudio. Ask the user whether to move the key to the paid tier: the report's monthly-cost table puts a 16-minute edition at about $0.16-0.22.
2. **Funnel exposure was never proposed.** Once the Gemini edition is published, propose
   `tailscale funnel --bg --https=8443 --set-path=/<feed token> /home/bryan/.local/share/sase-listen/feed`
   through `/sase_gate`, or `/sase_sudo` if root is required. Use the token rotated by the sase-1e3 landing tale: the original token was printed into a public bead note and must not be used. Read it with `sase-listen feed --show-url` and never paste it into notes. Per the plan, the gate notes must explain:
   - only the feed directory is exposed, under an unguessable path;
   - port 443 stays tailnet-only;
   - the tailnet policy needs the `funnel` node attribute;
   - how to subscribe in AntennaPod.

---

\## Bug

- **Location:** `apollo: ~/.config/sase-listen/config.yml narrator gemini (api_key_command pass show gemini_cli_api_key, free tier); feed dir ~/.local/share/sase-listen/feed`

sase-listen render <research>/202610/commute_audio_from_markdown/commute_audio_from_markdown_narration.md -n gemini -> 429 RESOURCE_EXHAUSTED after ~10 synth requests/day; tailscale funnel status -> tailnet only

No Gemini-narrated edition exists yet, so the default narrator is unproven at full length, and the phone podcast feed is unreachable off-tailnet

## Notes

[2026-10-26T17:49:02Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. sase-listen docs/field-notes.md 'Proof episode' records a full gemini/gemini-3.8-flash-tts Charon edition published to the apollo feed; docs/podcast-feed.md says the live setup deliberately uses tailnet-only 'tailscale serve' instead of Funnel (commit 0e03944 onward), so both blockers are resolved or superseded.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ej: sase-listen apollo rollout unfinished: Gemini free-tier quota blocks the first real edition and auditions; Funnel feed exposure never proposed [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:45][1] | Related open rollout bead for the sase-listen AntennaPod setup report | 1 |
| read-by | [agent:sase-1g7.land][2] | Check whether the existing apollo quota rollout report duplicates content-blocked recovery or Mac install | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.45.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1g7.land/README.md

<!-- sase:referenced-by:end -->
