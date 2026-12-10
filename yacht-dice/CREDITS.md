# Yacht Dice: asset credits

The dice (rounded cubes, pips, glow), the tray frame and felt shape, the score sheet, the rings, sparks and the game itself are made in code by vinish.dev. Outside assets:

## Room panoramas (Poly Haven, CC0) — tonemapped webp by tools/tex.mjs
- `textures/env-den` — https://polyhaven.com/a/fireplace
- `textures/env-harbour` — https://polyhaven.com/a/small_harbour_sunset
- `textures/env-attic` — https://polyhaven.com/a/pine_attic
- `textures/env-neon` — https://polyhaven.com/a/neon_photostudio (darkened a little)

## Felt and surfaces (Poly Haven, CC0) — colour + normal maps by tools/tex.mjs, tinted in code
- `textures/felt` — https://polyhaven.com/a/velour_velvet (made grey and lighter so one map takes every felt colour)
- `textures/walnut` — https://polyhaven.com/a/american_walnut_veneer
- `textures/teak` — https://polyhaven.com/a/teak_veneer
- `textures/maple` — https://polyhaven.com/a/white_maple_veneer
- `textures/flamed` — https://polyhaven.com/a/flamed_black_veneer
- `textures/tabletop` — https://polyhaven.com/a/wood_table_worn
- `textures/deck` — https://polyhaven.com/a/wood_floor_deck
- `textures/pine` — https://polyhaven.com/a/coated_pine
- `textures/blackplanks` — https://polyhaven.com/a/black_painted_planks

## Props (Poly Haven, CC0) — webp textures + meshopt by tools/pack.mjs
- `models/oillamp.glb` — https://polyhaven.com/a/vintage_oil_lamp
- `models/watch.glb` — https://polyhaven.com/a/vintage_pocket_watch
- `models/compass.glb` — https://polyhaven.com/a/seadogs_compass
- `models/shell.glb` — https://polyhaven.com/a/lambis_shell
- `models/clock.glb` — https://polyhaven.com/a/alarm_clock_01
- `models/bowl.glb` — https://polyhaven.com/a/wooden_bowl_01
- `models/boombox.glb` — https://polyhaven.com/a/boombox
- `models/gamepad.glb` — https://polyhaven.com/a/gamepad

## Sounds (Freesound, CC0) — cut, faded and normalised by tools/sounds.py
- dice rolling on felt `snd/roll1-4` — https://freesound.org/s/185982/ ; `snd/roll5`, `snd/clack1` — https://freesound.org/s/629982/
- `snd/clack2` — https://freesound.org/s/235489/
- dice shaken in a hand `snd/shake1` — https://freesound.org/s/629983/ ; `snd/shake2` — https://freesound.org/s/662324/
- hold, let go, clicks, menu and tick `snd/hold`, `snd/free`, `snd/click`, `snd/ui`, `snd/tick` — https://freesound.org/s/629181/
- pencil on paper `snd/write1`, `snd/write2` — https://freesound.org/s/336381/
- yacht fanfare `snd/yacht` — https://freesound.org/s/607207/
- bonus chime `snd/chime` — https://freesound.org/s/878601/
- win `snd/win` — https://freesound.org/s/521949/ ; cheer `snd/cheer` — https://freesound.org/s/462362/
- lose `snd/lose` — https://freesound.org/s/626260/ ; refused `snd/nope` — https://freesound.org/s/104002/
- fire ambience `snd/amb-den` — https://freesound.org/s/852107/
- harbour ambience `snd/amb-harbour` — https://freesound.org/s/328808/
- rain on the roof `snd/amb-attic` — https://freesound.org/s/833924/
- city night `snd/amb-neon` — https://freesound.org/s/427841/

## Fonts (Google Fonts, SIL Open Font License 1.1) — subset woff2 by tools/fonts.py
- `fonts/title.woff2` — Alfa Slab One (licence in fonts/OFL-AlfaSlabOne.txt)
- `fonts/hand.woff2` — Caveat Bold (licence in fonts/OFL-Caveat.txt)

## Code libraries (from jsDelivr, not in this folder)
- three.js 0.170.0 (MIT) — https://threejs.org
- cannon-es 0.20.0 (MIT) — https://github.com/pmndrs/cannon-es
