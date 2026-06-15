# LLM Council: Roblox Market Analysis & Game Concept Selection

Date: 2026-06-11
Method: LLM Council — 4 independent members (Claude Fable, Opus, Sonnet, Haiku), each with mandatory web research; anonymous peer review (each member ranked the others without knowing authorship); chairman synthesis (Fable).
Input context: user-provided ChatGPT analysis PDF (ASMR keyboards, rejected ideas: meme tycoon, ASMR studio, eco island, AI terrarium, zen/pottery/cleaning sims).
User constraints: ONE project, dead-simple core ("run around and it works"), залипательно (sticky/satisfying), relaxing yet addictive, original (not a clone), buildable solo + AI in ~1–2 weeks, TikTok-viral potential.

---

## Chairman's Final Answer

### 1. Where the market actually is (June 2026)

Roblox remains enormous: roughly ~10.25B engagement hours per month and on the order of ~140M daily users (figures approximate). Two patterns define 2025–2026:

- **Vertical, culture-driven hits.** Grow a Garden reached ~1B visits within roughly its first month and holds ~1M+ CCU; Steal a Brainrot peaked around ~25M CCU in late 2025. Timing and a culturally resonant hook beat budget every time.
- **Brutal churn for followers.** Roughly 80% of 2024's viral top-50 fell out of the top 200 by early 2026. Late clones in a niche pull ~200–300 CCU — scraps.

**Saturated lanes (do not enter):** brainrot games (audience fatigue plus reported IP/legal pressure on clones), Grow-a/Steal-a derivatives, generic simulators, pressure-washing sims, and — critically — keyboard/ASMR tower worlds. Keyboard ASMR Towers (Oct 2025, 75M+ visits) already spawned 6–8 reskins; that exact niche is closed. What transfers is its *formula*, not its skin.

**Open lanes (validated demand, no Roblox owner yet):**
1. TikTok's hottest "satisfying" format is AI-generated ASMR of impossible materials — glass fruit slicing, kinetic-sand cutting, 10M+ view Shorts — and there is no playable Roblox answer to that feed.
2. Sensory + light-RNG hybrids work: Slime RNG (~450M visits in months, estimate) and Unboxing Simulator (~271M visits) prove that "reveal + collect" bolted onto a sensory loop multiplies retention.
3. The algorithm rewards retention and co-play, and mobile-first performance is the entry ticket.

Ruled out explicitly: microphone-driven mechanics (e.g., blowing out candles). Roblox's audio-input API is restricted to age-verified 13+ voice-chat users — it excludes the core Gen Alpha audience and is not "simple to build."

### 2. Why keyboard worlds are "залипательные" — five mechanisms

1. **Locomotion = interaction.** Walking IS the verb. Zero tutorial, zero failure state, payoff under 100ms per step.
2. **Sound-first design.** Audio is the actual reward; satisfaction scales with movement speed.
3. **Scale contrast.** It's fun because you are ON a giant familiar object — ant-sized on something mundane.
4. **Watch–play symmetry.** A raw, unedited gameplay clip is already a finished TikTok — and the best clips must work with sound OFF (muted autoplay), so the visual alone must carry the loop.
5. **Light variable-ratio collection.** A small RNG layer (rare finds, an index to complete) converts a 3-minute toy into a 30-minute session. A half-finished visible state that "begs completion" deepens this.

Any new game must hit all five — with a new verb, not a new skin.

### 3. The decision: "Unzip a World"

Four candidates evaluated: multiplayer giant-soap carving (Soap Factory), mic-driven candle ritual (Candleblow), kinetic-sand slice-runner (Slice World), unzip-the-world runner (Unzip a World). **Winner: Unzip a World.**

The strongest runner-up was Slice World — marginally simpler to build, but structurally still the keyboard-tower loop with a new verb: the weakest moat in a market where reskins die at 300 CCU. Unzip a World runs on the same trivial tech tier yet adds a **curiosity gap** ("what's under this layer?") and the proven **reveal+collect meta**. Soap Factory loses the locomotion mechanism entirely (stationary clicking). Candleblow dies on the mic API restriction.

**Call:** Unzip a World as the chassis, absorbing Slice World's best asset as a layer theme — one unzipped layer is crumbly kinetic sand with clean-cut particles and slice audio. Pure theming: zero new systems, no MVP bloat.

**Pitch:** A plush pastel world is held together by giant zippers, and you are the zipper slider. Sprint along a seam — *zzzrrrip*, pitch rising with your speed — and the world peels open under your feet: grass unzips into chocolate, chocolate into kinetic sand, sand into glass fruit. Sewn between layers are RNG "pocket finds" (Common → Mythic) for a collection index. Seams re-zip after a minute, so the world is infinitely re-runnable. Hits all five mechanisms; the playable answer to the AI glass-fruit ASMR feed; nothing like it exists on Roblox (verified: only an unrelated 2019 "ZIP ZIP" and Unboxing Simulator, which validates the reveal psychology).

### 4. MVP plan (solo + AI, 2 weeks)

**Core loop:** run a seam → world unzips (sound + peel + particles) → layer reveal → chance of pocket find → currency → buy +Speed/+Width/sound skins → unzip faster and wider → re-zipped seams invite re-runs.

**Key technical risk (animated flaps on mobile) solved by architecture:** server stores only tiny per-seam state (0–1 progress float + re-zip timestamp), never animates. All flap motion is client-side CFrame tweens driven by replicated state. Flap segments anchored, non-collidable (CanCollide/CanQuery/CanTouch off — zero physics cost); walkable floor swaps via transparency, never by moving the part under the player. Budgets: ~24 segments per seam, ~40 simultaneously tweening flaps, distance LOD (far seams snap open/closed), pooled particles culled beyond ~150 studs, StreamingEnabled on.

**Week 1:** D1–2 greybox island, seam data model, walk-on-seam detection, server state + replication. D3 client flap tweens, floor swap, pitched zip loop; first low-end Android test (early, not at the end). D4 three layer themes: plush grass → kinetic-sand crumble (the slice verb) → glass fruit/neon. D5–6 pocket finds: ~20-item rarity table, pickup, currency, collection index UI. D7 +Speed/+Width upgrades, re-zip timer.

**Week 2:** D8–9 meters-unzipped leaderboard, daily streak with free pocket roll, sound-skin shop. D10 onboarding: spawn standing ON a seam so second one of play is already unzipping. D11–12 mobile optimization, budget enforcement, soak test. D13 icon, 3 thumbnail variants, record 5–10 clips. D14 soft launch + analytics (session length, seams/session, D1 retention).

**Three TikTok formats:** (1) "Unzipping the ocean" — water peels into chocolate; works muted, rewards sound-on. (2) "I unzipped a glass strawberry island" — playable riff on the AI-ASMR feed. (3) "Unzip until Mythic" — creator-bait loop ending on the rarity flash.

**Cadence:** weekly new island (new layer order + 3–5 index items), rotating "golden seam" event, monthly index seasons. Whichever layer clips best on TikTok becomes next week's island.

**Honest risks:** (1) Mobile perf — mitigated above; test from day 3. (2) Fast cloners — moat is the zip sound identity, the index meta, weekly shipping speed; make clones chase you. (3) Glass-fruit trend fades — it's one swappable theme, not the core; unzip-reveal-collect is trend-agnostic.

---

## Council Scoreboard

| # | Model | Concept | Avg peer rank | Gist |
|---|-------|---------|---------------|------|
| B | Claude Fable | Unzip a World | 1.00 — unanimous #1 (3/3 reviewers) | Zipper-slider runner: locomotion + reveal curiosity gap + RNG collection |
| D | Claude Opus | Slice World | 1.67 | Kinetic-sand slice-runner; cleanest facts, simplest MVP; absorbed as a layer theme |
| A | Claude Sonnet | Soap Factory | 2.33 | Shared giant-soap carving; deep niche research but stationary (loses locomotion) + inflated stats |
| C | Claude Haiku | Candleblow | 3.00 — unanimous last | Mic-blown candle ritual; fresh "quiet social" read, killed by Roblox mic API restriction |

Reviewer rankings: Fable (saw A,C,D): D > A > C · Opus (saw A,B,C): B > A > C · Sonnet (saw B,C,D): B > D > C · Haiku (saw A,B,D): B > D > A.

## Key Disagreements

1. **Originality of the winner.** One reviewer argued unzip is "the keyboard loop with a new verb" (thin moat); the majority found the curiosity gap + collection meta a real structural difference. Chairman sided with the majority and folded the slice verb in as a layer theme.
2. **Buildability vs. depth.** The only reviewer who never saw Unzip a World preferred Slice World for buildability; the chairman neutralized this by resolving Unzip's main technical risk (mobile flap animation) with client-side tween architecture + hard perf budgets.
3. **Data precision.** Several headline stats (lifetime visit totals, "4+ lawsuits", exact CCU bands, Slime RNG 450M) were flagged as over-precise or unverifiable → treated as estimates in the final answer.

## Consolidated Sources (from members' research)

- https://studiokrew.com/blog/top-roblox-games-may-2026/
- https://www.bloxquiz.gg/stats/most-played
- https://www.statista.com/statistics/1220905/roblox-most-visited-games/
- https://www.bloomberg.com/news/articles/2026-03-24/roblox-s-hit-game-steal-a-brainrot-battles-its-many-imitators
- https://rowatcher.com/news/one-year-on-the-charts-what-really-happens-after-a-roblox-game-goes-viral
- https://rowatcher.com/news/is-the-brainrot-trend-dying-what-ccu-data-from-three-top-games-reveals
- https://www.rolimons.com/game/92609075599517 (Keyboard ASMR Towers)
- https://www.rolimons.com/game/92416421522960 (Slime RNG)
- https://servicespv.com/en/roblox/stats/keyboard-asmr-troll-tower-by-slushy-delight-roblox
- https://quantilus.com/article/glass-fruit-rainbow-drips-inside-tiktoks-viral-ai-generated-asmr-craze/
- https://trending.knowyourmeme.com/editorials/guides/whats-with-the-ai-apple-meme-and-fruits-eating-fruit-videos-on-tiktok-the-viral-ai-asmr-trend-turned-meme-explained
- https://www.tiktok.com/discover/zipper-asmr
- https://www.gamedeveloper.com/business/roblox-s-grow-a-garden-had-nearly-22-million-concurrent-users-in-july
- https://www.roblox.com/games/92609075599517/Keyboard-ASMR-Towers
- https://www.roblox.com/games/3025990139/Unboxing-Simulator
- https://viryze.com/blog/tiktok-gaming-trends-2026

## Next Step

Pending user approval: create `projects/unzip-a-world/` from `template/` per workflow 01, then a detailed plan per workflow 02 (`plans/2026-06-11-detailed-plan.md`).
