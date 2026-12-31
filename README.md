<div align="center">

# GBAlatro: Vanilla Completed

**A standalone 41-Joker modpack for [GBAlatro](https://github.com/GBALATRO/balatro-gba)**

[![Latest Release](https://img.shields.io/github/v/release/perfectly-safe/GBAlatro-Vanilla-Completed?label=Download%20ROM&color=2ea44f&style=for-the-badge)](https://github.com/perfectly-safe/GBAlatro-Vanilla-Completed/releases/latest)
[![Jokers](https://img.shields.io/badge/Jokers-53%20Base%20%2B%2041%20Mod%20%2894%20Total%29-e05d44?style=for-the-badge)](#included-jokers-41)
[![Platform](https://img.shields.io/badge/Platform-Game%20Boy%20Advance-5865f2?style=for-the-badge)](#installation)

*41 faithful vanilla Balatro Jokers with custom `32x32` GBA pixel art, SRAM-saved Mod Config, and zero edits to base game code.*

</div>

---

## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/gameplay_baron_mime.png" width="360" alt="Baron and Mime triggering X1.5 Mult in Boss Blind" /><br />
      <sub><b>Boss Blind Scoring</b>: Baron + Mime triggering <code>X1.5</code> Mult alongside Burglar, Supernova &amp; Obelisk</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/shop_jokers.png" width="360" alt="Shop showing 7 custom-art Vanilla Completed Jokers" /><br />
      <sub><b>Custom GBA Pixel Art</b>: Golden Joker, Gros Michel, Baron, Mime, Obelisk, Smeared Joker &amp; Showman</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/joker_inspect_dagger.png" width="360" alt="Ceremonial Dagger tooltip and Credit Card negative balance" /><br />
      <sub><b>Faithful Mechanics</b>: Ceremonial Dagger scaling &amp; Credit Card debt (<code>-$6</code>)</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/mod_config.png" width="360" alt="In-game Mod Config menu" /><br />
      <sub><b>In-Game Mod Config</b>: Press <code>R</code> in the Mods Menu (saved to GBA SRAM)</sub>
    </td>
  </tr>
</table>

> **Disclaimer:** Fan-made non-profit mod for GBAlatro. All Balatro game concepts belong to LocalThunk / Playstack.

---

## Installation

### Option 1: Play immediately (no build tools needed)
1. Open the [**Releases**](https://github.com/perfectly-safe/GBAlatro-Vanilla-Completed/releases/latest) page and download **`GBAlatro-Vanilla-Completed-<version>.gba`**.
2. Load it in **mGBA**, **Delta**, **RetroArch**, or on real GBA hardware / flashcart. All **53 base Jokers + 41 Vanilla Completed Jokers (94 total)** are built right in.

### Option 2: Combine with other mods (prebuilt `.a` archive)
Requires a GBAlatro repo with the linker-section modding system (`mod-system`):
1. Download **`libmod_vanilla_completed.a`** from [**Releases**](https://github.com/perfectly-safe/GBAlatro-Vanilla-Completed/releases/latest).
2. Drop it into:
   ```text
   <your-balatro-gba-folder>/mods/vanilla_completed/lib/libmod_vanilla_completed.a
   ```
3. Run `make MODS=all`. The root `Makefile` auto-discovers and links it alongside any other mods in `mods/*/`.

### Option 3: Build from source
Clone this repo into GBAlatro's `mods/` folder and build with `MODS=all`:

```bash
cd <your-balatro-gba-folder>
git clone https://github.com/perfectly-safe/GBAlatro-Vanilla-Completed.git mods/vanilla_completed
make MODS=all
```

Or with Docker:
```bash
docker compose run --rm gbalatro make MODS=all
```

Toggle the pack on/off or tweak settings anytime from the in-game **MODS** menu (Main Menu -> **MODS** -> press **`R`** for Config).

---

## Included Jokers (41)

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
| 23 | **Ceremonial Dagger** | Uncommon | $6 | When Blind is selected, destroy Joker to the right and permanently add 2x its sell value to Mult |
| 24 | **Faceless Joker** | Common | $4 | Earn $5 if 3 or more face cards are discarded at the same time |
| 25 | **Oops! All 6s** | Uncommon | $4 | Doubles all listed probabilities (e.g., 1 in 2 -> 2 in 2, 1 in 6 -> 2 in 6) |
| 26 | **Merry Andy** | Uncommon | $7 | +3 discards each round, -1 hand size |
| 27 | **Cloud 9** | Uncommon | $7 | Earn $1 for each 9 in your full deck at end of round |
| 28 | **Mr. Bones** | Uncommon | $5 | Prevents Death if chips scored are at least 25% of required chips (self destructs) |
| 29 | **Arrowhead** | Uncommon | $7 | Played cards with Spade suit give +50 Chips when scored |
| 30 | **Bloodstone** | Uncommon | $7 | 1 in 2 chance for played cards with Heart suit to give X1.5 Mult when scored |
| 31 | **Onyx Agate** | Uncommon | $7 | Played cards with Club suit give +7 Mult when scored |
| 32 | **Rough Gem** | Uncommon | $7 | Played cards with Diamond suit earn $1 when scored |
| 33 | **Turtle Bean** | Uncommon | $6 | +5 hand size, reduces by 1 every round |
| 34 | **Riff-raff** | Common | $6 | When Blind is selected, create 2 Common Jokers (Must have room) |
| 35 | **Castle** | Uncommon | $6 | Gains +3 Chips per discarded `<Suit>` card, suit changes every round |
| 36 | **The Idol** | Uncommon | $6 | Each played `<Rank>` of `<Suit>` gives X2 Mult when scored, card changes every round |
| 37 | **Chaos the Clown** | Common | $4 | 1 free Reroll per shop |
| 38 | **Delayed Gratification** | Common | $4 | Earn $2 per discard if no discards are used by end of round |
| 39 | **Gift Card** | Uncommon | $6 | Add $1 of sell value to every Joker at end of round |
| 40 | **Ice Cream** | Common | $5 | +100 Chips, -5 Chips for every hand played |
| 41 | **Troubadour** | Uncommon | $6 | +2 hand size, -1 hand each round |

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
- [@NoWhammies10](https://github.com/NoWhammies10)
- [@perfectly-safe](https://github.com/perfectly-safe) (mod implementation, pixel art & curation)

And huge thanks to the [GBAlatro](https://github.com/GBALATRO/balatro-gba) contributors for the GBA engine, and to **LocalThunk** & **Playstack** for creating Balatro.
