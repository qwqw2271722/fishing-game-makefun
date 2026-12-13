![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)
![rank](https://make.fun/badge/best-fishing-game-20261213-1200/qwqw2271722/fishing-game-makefun/rank.svg)
![reward](https://make.fun/badge/best-fishing-game-20261213-1200/qwqw2271722/fishing-game-makefun/reward.svg)
[Make the best fishing game](https://make.fun/bounty/best-fishing-game-20261213-1200)

# PIXEL POND — Dusk Fishing

A single-file, offline, fine-pixel-art fishing game made for the make.fun "Make the best fishing game" bounty.

## How to play
Open `game/index.html` in any browser, or run a local server:

```bash
node main.ts
```

Then open the printed local URL. No internet, no dependencies. Works on mobile and desktop (mouse, touch, or Space bar). Port can be set with the `PORT` environment variable.

One round lasts 2 minutes.

1. **Charge cast** — Hold to charge power (the bar oscillates, so timing matters), release to cast. A stronger cast reaches deeper water, where rarer fish live.
2. **Hook the bite** — Wait for the "!" prompt, then tap quickly. Too early scares the fish; too late and it escapes.
3. **Reel with tension control** — Hold to raise line tension, release to lower it. Keep the marker in the green zone to reel in fastest. Full tension snaps the line; zero tension lets the fish slip off. Stronger fish fight harder.

## Fish & scoring
7 species from COMMON Bluegill to LEGENDARY Dragon Eel, each with a distinct silhouette and markings. Score scales with rarity and weight. Every catch is recorded in the Fish Dex with count and best weight. Final score and catch count are shown at time-up, with a Play Again button.

## Repository layout
- `game/index.html` — the complete game, single file, offline, no external requests
- `main.ts` — Node 22 local static server (node built-ins only)
- `screenshots/` — preview images
- `vendor/` — official make.fun kit file, to be added verbatim before submission
- `transcripts/` — AI agent session records, to be added before submission

## License
MIT, see `LICENSE`.
