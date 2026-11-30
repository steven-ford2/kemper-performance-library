# Tone Junkie Everything Pack — revised source plan (updated 2026-11-30)

**Status: candidate selection only. No downloaded profile archive, imported Rig, connected Kemper, source filename, hardware bank occupancy, or audio level was inspected or altered.** User purchase confirmed as fulfilled at **$0** on Nov 29, 2026. This document changes *proposed source selection*, not the established 48 Performance specs.

Machine-readable **240-slot companion**: [data/tone_junkie_2026_source_candidates.json](../data/tone_junkie_2026_source_candidates.json). Existing `specs/*.json`, `data/performance_registry.json`, and the first-numeric-Favorites order stay authoritative. This layer does not replace source Rig names with guessed filenames.

## November 30 update — Inspired By packs were included in the received download

**User confirmation overrides the generic storefront exclusion for this specific order:** the user reports that their $0 fulfilled Everything Pack download *also came with Inspired By collections*. Do not silently exclude them in source selection. **We still have not inspected the actual download**, so exact bundle names, individual packs present, source Rig filenames, and stored Performances remain to be verified from the user's archive.

The published Kemper Inspired By catalog lists the following *candidate* factory-built collections. If all five are present, the vendor lists **49 full Performances** in total; that is not evidence that all 49 were in this particular download.

| Collection | Vendor-listed Performances | Where to compare in this project |
|---|---:|---|
| [Inspired by JM](https://tonejunkiestore.com/inspiredby/p/inspired-by-jm-kemper) | 10 | Mayer banks 06–12 and Favorites 01; especially Trust Myself, Gravity, Slow Dancing, Crossroads and I Guess I Just Feel Like |
| [Inspired by JH](https://tonejunkiestore.com/inspiredby/p/inspired-by-jh-kemper) | 11 | Hendrix banks 13–17 and Favorites 02; test vendor JTM45/100/Bassman captures against Purple Plexi 2.0 and JMP |
| [Inspired by Eddie](https://tonejunkiestore.com/inspiredby/p/inspired-by-eddie-kemper) | 8 | Van Halen bank 39 and Favorites 04; compare vendor Super Lead/SLO rigs with earlier proposed Plexi/JOSE rigs |
| [Inspired by Slash](https://tonejunkiestore.com/inspiredby/p/inspired-by-slash-kemper) | 7 | Optional audition for Marshall SuperLead/Jubilee amp character (e.g., Clapton Marshall bank 27); not historically a Clapton capture |
| [Inspired by THE 80s](https://tonejunkiestore.com/inspiredby/p/inspired-by-the-80s-kemper) | 13 | Optional rack-effects/stereo-reference material for 80s-inspired sounds; not an exact *Journeyman* or *Sob Rock* preset |

**Changed method:** import the existing commercial artist Performances to a separate Rig Manager local folder. Listen to each already-configured artist Rig, inspect its amp/cab, gain, effects, expression and Remote assignments, then *copy selected Rigs into the planned five-slot original banks* rather than overwriting user work or assuming the vendor's bank layout is ideal. A vendor factory Performance may already be an excellent starting point; do not rebuild its effects spec without A/B comparison.

**Priority 1:** JM Inspired By vs owned Sinewave Continuum for Mayer songs. **Priority 2:** JH Inspired By vs Purple Plexi 2.0 for Hendrix. **Priority 3:** Eddie Inspired By vs Plexi/JOSE for Van Halen. Clapton *Journeyman* stays centered on the separate SOLD 100 amp pack, because no dedicated Inspired By Clapton collection appears on the current catalog.

## What to audition first

| Priority | Main candidate source | Why / fidelity limit |
|---|---|---|
| Mayer: Don't Trust, Gravity, Slow Dancing | **Owned Sinewave Continuum OD** | Preserve this source rather than replace it just because Tone Junkie has more amps. Audition its specific captures. |
| Hendrix: 1967–70 | **Purple Plexi 2.0**, then **1968 Mars JMP Super PA 100 2.0** | Era/gain/cab variation is necessary; fuzz, vibe and rotary remain separate effects. |
| SRV | **64 Vibeverb 2.0**, then **String Singer** and **65 Twin Verb** | SSS and Fender are not equivalent; select by song, pickup, gain and cab. |
| Clapton: Beano/Cream | **18 Watt Custom** / **Purple Plexi 2.0** | Stopgap approximations, **not** a verified JTM45/Bluesbreaker capture. |
| Clapton: Journeyman/24 Nights | **SOLD 100** | Amp family is correct. Greenback/G12H30 store cabs are different from Clapton's EVM12L stage cabinets. |
| Robben Ford | **DMBL ODS 124**, **ODS 183**, **DMBL HRM** | Different Dumble circuits; do not interchange without audition. |
| Van Halen | **Purple Plexi 2.0**, **JOSE 100**, **SOLD 100** | Early EVH needs vintage Plexi, not a later 5150 amp. |
| Andy Timmons | **Loanster** clean/lead, **Trident** aggressive; original Electric Gypsy **VHT Pitbull is not covered by these** | Lone Star/Stiletto represent later Timmons live sound rather than exact original recording. |
| Vai / Gilbert / Becker | **BE50LX**, **Mars LJ 800**, **Mars 2204**, compare **SOLD 100** | Carvin, Laney and other historically correct sources not verified; alternatives are tonal substitutes. |
| Eagles / Fleetwood Mac | **57 5e3 Deluxe**, **66 AC30 2.0**, **Hi What 504**, **65 Twin Verb** | Instrument/era matters; acoustic/nylon/12-string parts cannot be reproduced by swapping electric amp profiles. |

## Favorites 01–05 — retain order, revise amp candidates

These five **existing** Favorites use full-copy blueprints, not newly invented slots. Amp source rows below refer to the exact same songs already preserved in `specs/favorites.json`.

| Proposed bank | Slot 1 | Slot 2 | Slot 3 | Slot 4 | Slot 5 |
|---|---|---|---|---|---|
| **01 Mayer + Clapton** | Trust: Sinewave | Gravity: Sinewave | Slow Dancing: Sinewave | Beano: 18 Watt Custom* | Layla: 65 Champ 2.0* |
| **02 Hendrix + SRV** | Purple Haze: Purple Plexi 2.0 | Little Wing: 1968 JMP 2.0 | Machine Gun: Purple Plexi 2.0 | Pride and Joy: Vibeverb 2.0 | Texas Flood: String Singer |
| **03 Beck + blues** | Cause We've Ended as Lovers: 65 Twin | Freeway Jam: Purple Plexi | Led Boots: Mars 2204 | Pretending: SOLD 100 | Lenny: 65 Twin |
| **04 Shred + VH** | Vai: BE50LX* | Gilbert: Mars LJ 800* | Becker: Mars 2204 | VH1: Purple Plexi 2.0 | Fair Warning: Purple Plexi 2.0 |
| **05 Eagles + Rumours** | One of These Nights: Tweed Deluxe | Witchy Woman: 65 Twin* | Dreams: 65 Twin | Go Your Own Way: Hiwatt | The Chain outro: Hiwatt |

\* Tones are **approximations**, not a declaration of matching original amplifier circuit; audition against alternatives before building.

## The higher-priority special Performances

### 30 — Eric Clapton: Journeyman

| Slot | Original song target | Tone Junkie candidate | Initial sonic strategy |
|---|---|---|---|
| 1 | Pretending | SOLD 100 | Medium gain, active midboost approximation, chorus available, restrained rack delay |
| 2 | Bad Love | SOLD 100 | More lead sustain than slot 1, but avoid modern high-gain compression |
| 3 | Old Love | SOLD 100 | Smooth vocal lead, sensitive neck pickup, delay/reverb for solo depth |
| 4 | Running on Faith | SOLD 100 low-gain | Cleaner response, controlled breakup and spatial processing; test against cleaner amp alternatives |
| 5 | No Alibis | SOLD 100 | Crunch with restrained 1989-style stereo modulation |

**Key cabinet constraint:** Tone Junkie's SOLD 100 documentation specifies 1969 Marshall Greenbacks and 1970 Orange G12H30 cabinet captures (66 studio + 15 direct profiles). Clapton's touring Soldano chain used EVM12L-equipped cabinets. An EVM12L cabinet substitution is a test, **not** something known to exist in this purchased ZIP. Try the actual pack's Studio captures before swapping; changing cab can affect the result unpredictably. Hardware stereo output must be checked before assuming stereo chorus/delay will be heard.

### 40 — Andy Timmons / Guthrie Govan

| Slot | Candidate | Why |
|---|---|---|
| 1 Electric Gypsy | Loanster medium-drive / Trident alternative | Excellent later-live Timmons response, **not** original VHT Pitbull recording circuit |
| 2 Gypsy Clean | Loanster clean | Higher headroom, touch-sensitive clean; use restrained ambience |
| 3 Govan Waves | BE50LX or Loanster alternative | Cornford exact source not confirmed; lower gain, prioritize response |
| 4 Govan Fives | BE50LX or SOLD 100 | Singing midrange with fast attack, not overly saturated |
| 5 Aristocrats | BE50LX or MRK7 | Modern fusion lead stand-in, not an exact Victory/Cornford capture |

### 38 / 39 — Shred and Van Halen

For 38 Vai: try BE50LX then SOLD 100; Gilbert: Mars LJ 800 then BE50LX, checking note separation; Becker: Mars 2204 / Silver Jubilee. For 39 VH: early albums Purple Plexi 2.0; darken/shape Fair Warning separately; JOSE 100 for a hotter alternate. The *5150* album (1986) predates the Peavey 5150 amp (1992); do not replace early VH profiles wholesale with a modern 5150 capture.

## How to select the actual best Rig

1. **Import and tag** local owned Tone Junkie packs and Sinewave. Record actual source names into ignored `state/local_inventory.json`; never upload commercial `.kipr`/`.krig` binaries, paid presets, or pack ZIPs to GitHub.
2. **Create shortlist**: at each amp family pick clean/edge/crunch/lead captures based on the *captured source gain and cab*, not Kemper's generic gain knob or the Liquid/2.0 badge.
3. **Blind or at least level-match audition**: fixed guitar/pickup, identical monitoring, compare 2–3 candidates, riff + single-note articulation + rolled-back volume. Score attack fidelity, compression, low-end separation, sustain, cleanup and hiss, 0–5 each. Repeat after overnight listening if uncertain.
4. **Use the existing per-slot effects/Remote mappings** in `specs/*.json` as starting points, not guaranteed installable preset names. Remote I–IIII are effect on/off buttons, **not** five extra Rigs. Check pedal wah versus volume behavior.
5. **Non-destructive implementation**: physical bank occupancy and separate backups first. Pilot Favorites 01, store, switch away, reload, verify all five Rigs and switch state; no unverified batch writes.

## Source and inclusion uncertainty

Tone Junkie's official [Kemper catalog](https://tonejunkiestore.com/profile-packs) lists the candidate packs. The [Everything Pack terms](https://tonejunkiestore.com/profile-packs/p/everything-pack) publicly say Inspired By packs are excluded and future releases are not a subscription. **However, the user reports their specific November 29 fulfilled download contained Inspired By content.** Treat that as positive user evidence of extra entitlement, while validating the actual included pack folders and exact Rig/Performance filenames locally; vendor bundle policy alone cannot establish this order's contents. Sinewave Continuum OD was purchased separately. No additional purchases are required for this trial plan.
