# GBAlatro — Vanilla Completed

A standalone **28-Joker modpack** for [GBAlatro](https://github.com/GBALATRO/balatro-gba) using the linker-section modding system (`mods/*/`). Adds 28 faithful vanilla Balatro Jokers (all with custom GBA pixel art, standalone `32×32` 4bpp sprites, and in-game Mod Config options) without touching a single line of base game code.

> **Disclaimer:** Fan-made non-profit mod for GBAlatro. All Balatro game concepts belong to LocalThunk / Playstack.

---

## Installation

### Option 1: Play immediately (easiest — no terminal required)
1. Go to the **Releases** tab and download **`GBAlatro-Vanilla-Completed-<version>.gba`**.
2. Open it directly in **mGBA**, **Delta**, **RetroArch**, or on real GBA hardware / flashcart — all 53 base Jokers + 28 Vanilla Completed Jokers (**81 total**) are already built in!

### Option 2: Prebuilt `.a` archive (for combining multiple mods)
Requires a GBAlatro repo with the linker-section modding system (`mod-system`):
1. Download **`libmod_vanilla_completed.a`** from the **Releases** tab.
2. Place it at:
   ```text
   <your-balatro-gba-folder>/mods/vanilla_completed/lib/libmod_vanilla_completed.a
   ```
3. Run `make MODS=all` — the root `Makefile` auto-discovers and links it alongside any other mods in `mods/*/`.

### Option 3: Build from source
Clone this repo directly into GBAlatro's `mods/` folder and build with `MODS=all`:

```bash
cd <your-balatro-gba-folder>
git clone https://github.com/perfectly-safe/GBAlatro-Vanilla-Completed.git mods/vanilla_completed
make MODS=all
```

Or with Docker:
```bash
docker compose run --rm gbalatro make MODS=all
```

You can toggle the pack on/off and edit its settings anytime from the in-game **MODS** menu (Main Menu → **MODS** → press **`R`** for Config).

---

## Included Jokers (28)

| # | Joker | Rarity | Price | Effect |
|---:|---|---|---:|---|
| 1 | **Golden Joker** | Common | $6 | Earn $4 at end of round |
| 2 | **Gros Michel** | Common | $5 | +15 Mult; 1 in 6 chance destroyed at round end (unlocks Cavendish) |
| 3 | **Cavendish** | Common | $4 | X3 Mult; 1 in 1000 chance destroyed at round end *(unlocked after Gros Michel goes extinct)* |
| 4 | **Supernova** | Common | $5 | Adds the number of times played poker hand was played this run to Mult |
| 5 | **Green Joker** | Common | $4 | +1 Mult per hand played, -1 Mult per discard |
| 6 | **Square Joker** | Common | $4 | Gains +4 Chips if played hand has exactly 4 cards |
| 7 | **Smeared Joker** | Uncommon | $7 | Hearts & Diamonds count as the same suit; Spades & Clubs count as the same suit |
| 8 | **Flash Card** | Uncommon | $5 | Gains +2 Mult per reroll in the Shop |
| 9 | **Card Sharp** | Uncommon | $6 | X3 Mult if played poker hand has already been played this round |
| 10 | **Hit the Road** | Rare | $8 | Gains +X0.5 Mult for every Jack discarded this round (resets at round end) |
| 11 | **Mime** | Uncommon | $5 | Retrigger all card held-in-hand abilities |
| 12 | **Baron** | Rare | $8 | Each King held in hand gives X1.5 Mult |
| 13 | **Wee Joker** | Rare | $8 | Gains +8 Chips when each played 2 is scored |
| 14 | **Invisible Joker** | Rare | $8 | After 2 rounds, sell this card to duplicate a random Joker |
| 15 | **Runner** | Common | $5 | Gains +15 Chips if played hand contains a Straight |
| 16 | **Burglar** | Uncommon | $6 | When Blind is selected, gain +3 Hands and lose all discards |
| 17 | **Swashbuckler** | Common | $4 | Adds the sell value of all other owned Jokers to Mult |
| 18 | **Juggler** | Common | $4 | +1 hand size |
| 19 | **Madness** | Uncommon | $7 | On Small or Big Blind, gain +X0.5 Mult and destroy a random Joker |
| 20 | **Showman** | Uncommon | $5 | Joker cards may appear multiple times in the Shop |
| 21 | **Obelisk** | Rare | $8 | Gains +X0.2 Mult per consecutive hand played without playing your most played poker hand |
| 22 | **Credit Card** | Common | $1 | Go up to -$20 in debt |
| 23 | **Ceremonial Dagger** | Uncommon | $6 | When Blind is selected, destroy Joker to the right and permanently add 2× its sell value to Mult |
| 24 | **Faceless Joker** | Common | $4 | Earn $5 if 3 or more face cards are discarded at the same time |
| 25 | **Oops! All 6s** | Uncommon | $4 | Doubles all listed probabilities (e.g., 1 in 2 → 2 in 2, 1 in 6 → 2 in 6) |
| 26 | **Merry Andy** | Uncommon | $7 | +3 discards each round, -1 hand size |
| 27 | **Cloud 9** | Uncommon | $7 | Earn $1 for each 9 in your full deck at end of round |
| 28 | **Mr. Bones** | Uncommon | $5 | Prevents Death if chips scored are at least 25% of required chips (self destructs) |

---

## In-Game Mod Config (`R` in Mods Menu)

All settings persist in GBA SRAM:
- **Banana Odds** (`1 in 6` / `1 in 4` / `1 in 8` / `Never`): Adjusts Gros Michel's end-of-round extinction odds.
- **Cavendish** (`Normal` / `Unlocked`): `Normal` unlocks Cavendish only after Gros Michel goes extinct; `Unlocked` opens Cavendish in the Shop from round 1.
- **Madness Safe** (`OFF` / `ON`): Lets Madness still scale `+X0.5 Mult` on Small/Big Blinds without destroying other Jokers.

---

## Credits

Special thanks to the talented artists whose Joker pixel art made this modpack possible:
- [@GreenNinja2525](https://github.com/GreenNinja2525)
- [@MathisMartin31](https://github.com/MathisMartin31)
- [@bzxgcs](https://github.com/bzxgcs)
- [@perfectly-safe](https://github.com/perfectly-safe) (mod implementation, pixel art & curation)

And huge thanks to the [GBAlatro](https://github.com/GBALATRO/balatro-gba) contributors for the GBA engine, and to **LocalThunk** & **Playstack** for creating Balatro.
