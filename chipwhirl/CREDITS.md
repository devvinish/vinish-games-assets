# Chipwhirl: asset credits

## Sounds (Freesound, CC0) — cut, faded and levelled by tools/sounds.py
Reused from the earlier dice games (Ten Thousand, Pig):
- `snd/roll1` — "GAMEMisc_Dice Roll On Wood_Jaku5.wav" by jakubp.jp, https://freesound.org/s/558204/
- `snd/roll2`, `snd/roll3` — "6-Sided Die Rolled on Wood Table" by aunrea, https://freesound.org/s/485950/
- `snd/roll4` — "Dice Rolling Sound - WOOD SURFACE" by Christopherderp, https://freesound.org/s/342202/
- `snd/roll5` — "Rolling Dice_ wooden surface.wav" by ARodLRU2018, https://freesound.org/s/662320/
- `snd/shake1` — "diceshake.wav" by Zaxtor99, https://freesound.org/s/147530/
- `snd/shake2` — "Shaking and rolling dice" by dylanperitz, https://freesound.org/s/444186/
- `snd/clack1` — "Small Wood Piece Sound" by qubodup, https://freesound.org/s/822567/
- `snd/clack2` — "Quick Clack" by effectator, https://freesound.org/s/443328/
- `snd/click`, `snd/ui` — "Starry_UI_Click_63" by SignatureSoundsOrg, https://freesound.org/s/876010/
- `snd/nope` — "UI Button Sound (Cancel / Back / Exit)" by Nomagician, https://freesound.org/s/833628/
- `snd/tada` — "Tada Fanfare F" by plasterbrain, https://freesound.org/s/397354/
- `snd/fanfare` — "Success Fanfare Trumpets.mp3" by FunWithSound, https://freesound.org/s/456966/
- `snd/win` — "Happy jingle soft" by xkeril, https://freesound.org/s/688273/
- `snd/lose` — "End Game - Fail" by davidbain, https://freesound.org/s/135831/
- `snd/cheer` — "Small applause" by Breviceps, https://freesound.org/s/462362/
- `snd/bank1` — "Coins Falling Into Pile" by AKkingStudio, https://freesound.org/s/684167/
- `snd/tick` — "tick 2.wav" by Ayliffe, https://freesound.org/s/69935/
- `snd/bank2` — a two-note chime made in code by tools/sounds.py

Kept from Bunco: `snd/yay` (qubodup, https://freesound.org/s/182572/), `snd/crowd` (HowardV, https://freesound.org/s/264377/),
`snd/clap` (miuziqa, https://freesound.org/s/858309/), `snd/aww` (phmiller42, https://freesound.org/s/124996/),
`snd/amb-chatter` (dbspin, https://freesound.org/s/396684/).

New for Chipwhirl:
- `snd/chip1`..`snd/chip5` — poker chip clicks and tosses cut from https://freesound.org/s/201806/, https://freesound.org/s/201809/,
  https://freesound.org/s/560176/, https://freesound.org/s/706982/, https://freesound.org/s/707910/
- `snd/pile`, `snd/pour` — casino chips, https://freesound.org/s/633997/
- `snd/coins` — coins into a bowl, https://freesound.org/s/367273/
- `snd/music-fire` — https://freesound.org/s/572574/
- `snd/music-club` — https://freesound.org/s/512674/
- `snd/music-lodge` — https://freesound.org/s/659889/
- `snd/music-deck` — https://freesound.org/s/848704/
- `snd/amb-fire` — fireplace crackle, https://freesound.org/s/382616/
- `snd/amb-bar` — bar room, https://freesound.org/s/661686/
- `snd/amb-sea` — sea and wind, https://freesound.org/s/852826/
All CC0 (found with the Freesound CC0 filter), levelled with ffmpeg loudnorm.

## Poly Haven (CC0) — https://polyhaven.com, resized and packed by tools/tex.mjs and tools/pack.mjs
- Panoramas (`textures/env-*.webp`, projected as the room around the table): Fireplace (fire), Warm Bar (club),
  Wooden Lounge (lodge), Sundowner Deck (deck).
- Table, tray and cloth textures (`textures/*.webp`, colour + normal): Wood Planks Dirt (planks),
  Dark Wood (dwood), Lacquered Cherry Wood (cherry), Oak Veneer 01 (oak), Black Walnut Veneer 01 (bwalnut), Rosewood Veneer 1
  (rosewood), Velour Velvet (velvet), Denim Fabric (denim), Cotton Jersey (jersey), Brown Leather (leather).
  The cloth textures are tinted in the game.

## Font (SIL Open Font License 1.1)
- `fonts/title.woff2` — Titan One by Rodrigo Fuenzalida, a small subset from Google Fonts (licence in fonts/LICENSE-TitanOne.txt)

## Made in code for this game
The round table and its pedestal, the centre pot, the chips and their spot patterns, the L / C / R dice faces, the name tags,
the effects and the game itself.
