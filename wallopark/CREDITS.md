# WALLOPARK asset credits

Everything in `assets/` is either our own work, CC0 (public domain), or free for any use including commercial. Nothing here needs attribution except the motion capture data, which asks for a credit line; all sources are listed anyway.

## Models

All 21 models in `models/*.glb` come from the **vinish.dev free 3D model library** (https://vinish.dev/free-3d-models), which is our own work: baseball player (with its idle, walk and run clips), leather baseball, baseball glove, wooden bat, batting helmet, base, covered grandstand, bleachers, team dugout, stadium floodlight tower, stadium video screen, flagpole, ferris wheel, red-and-white lighthouse, coconut palm, royal palm, sailboat, cruising sloop, sightseeing blimp, popcorn cart and gold trophy cup. `tools/pack.mjs` shrinks their textures and packs them with meshopt. Team kits are recoloured by the game's code. The field, walls, signs, pier, sea, crowd and scoreboard picture are drawn by the game's own code; every sign and team name is invented.

## Movements (motion capture)

`models/clips.json`: the batting stance, swing, pitch, throw, catch and ground-ball pick-up are fitted from recordings in the **Carnegie Mellon University Motion Capture Database** (subjects 124, 141 and 143; takes 124_01, 124_02, 124_07, 124_08, 141_10, 141_11, 143_20), retargeted to our player's skeleton by `tools/mocap.mjs`. The database is free for any use, including commercial products; it asks for this credit:

> The data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217.

## Skies and ground textures

All from **Poly Haven** (https://polyhaven.com), CC0. Cropped, recoloured and resized by `tools/tex.mjs`.

- `textures/sky-day.webp`: Sunflowers (pure sky) HDRI
- `textures/sky-dusk.webp`: Belfast Sunset (pure sky) HDRI
- `textures/sky-night.webp`: Qwantani Moonrise (pure sky) HDRI, darkened and tinted blue
- `textures/grass.webp`: Leafy Grass
- `textures/dirt.webp`: Raked Dirt, tinted to infield clay
- `textures/planks.webp`: Weathered Planks
- `textures/sand.webp`: Coast Sand 01

## Sounds

See `CREDITS-sounds.md`: 24 Freesound recordings, every one CC0, with the page link for each.

## Code libraries

three.js r170 (MIT) with its GLTFLoader, SkeletonUtils and the meshopt decoder (MIT), loaded from jsDelivr.
