# Sea Battle: asset credits

The grids, their letters and numbers, the pegs, the aiming square, the salvo marks, the foam, the shells and their trails, the rain and snow, the radar sweep and the game itself are made in code by vinish.dev. Outside assets:

## Ship and prop models (vinish.dev free 3D model library, our own models, CC BY 4.0) — webp textures + meshopt by tools/pack.mjs
From https://vinish.dev/free-3d-models (files at models.vinish.dev):
- `models/carrier.glb` — Aircraft Carrier
- `models/cruiser.glb` — the 1940s big-gun warship (used as the Cruiser)
- `models/destroyer.glb` — Guided Missile Destroyer
- `models/submarine.glb` — Diesel Attack Submarine
- `models/patrol.glb` — Missile Corvette (used as the Patrol boat)
- `models/iceberg.glb` — Iceberg
- `models/buoy.glb` — Channel Buoy
- `models/island.glb` — Desert Island with Palm

## Effects (vinish.dev free VFX library, our own, made in code)
From https://vinish.dev/free-vfx: `fx/water_splash`, `fx/water_geyser_burst`, `fx/explosion`, `fx/fire_loop`, `fx/smoke_column_loop`, `fx/muzzle_flash_cannon`, `fx/underwater_explosion`, `fx/dark_smoke_puff`, `fx/steam_burst` (8x8 flipbook sheets, webp).

## Skies (Poly Haven, CC0) — tonemapped, cut to 2048x1024 webp by tools/phget.py
- `textures/sky-tropical.webp` — Kloofendal 48d Partly Cloudy (Pure Sky), https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky
- `textures/sky-storm.webp` — Overcast Soil (Pure Sky), https://polyhaven.com/a/overcast_soil_puresky
- `textures/sky-night.webp` — Kloppenheim 02 (Pure Sky), https://polyhaven.com/a/kloppenheim_02_puresky
- `textures/sky-arctic.webp` — Snow Field (Pure Sky), https://polyhaven.com/a/snow_field_puresky

## Sea
- `textures/waternormals.webp` — water normal map from the three.js examples (MIT licence), https://github.com/mrdoob/three.js/blob/r170/examples/textures/waternormals.jpg

## Sounds (Freesound, CC0) — cut, faded and normalised by tools/sounds.py
- `snd/cannon1`, `snd/cannon2`, `snd/cannonfar` — https://freesound.org/s/187767/
- `snd/cannon3` — https://freesound.org/s/853281/
- `snd/splash1` — https://freesound.org/s/442773/ · `snd/splash2` — https://freesound.org/s/469608/ · `snd/splash3` — https://freesound.org/s/519008/
- `snd/boom1` — https://freesound.org/s/482993/ · `snd/boom2` — https://freesound.org/s/165911/ · `snd/boom3` — https://freesound.org/s/209772/
- `snd/sink` — https://freesound.org/s/852167/ · `snd/bubbles` — https://freesound.org/s/539823/
- `snd/horn` — https://freesound.org/s/208714/
- `snd/win` — https://freesound.org/s/456966/ · `snd/lose` — https://freesound.org/s/841370/
- `snd/thunder`, `snd/amb-storm` — https://freesound.org/s/870414/
- `snd/ping`, `snd/mark` — https://freesound.org/s/808185/
- `snd/click`, `snd/unmark`, `snd/turn` — https://freesound.org/s/253168/
- `snd/amb-tropical` — https://freesound.org/s/813160/ · `snd/amb-night` — https://freesound.org/s/435369/ · `snd/amb-arctic` — https://freesound.org/s/450142/
- `snd/whistle`, `snd/pick`, `snd/place`, `snd/nope` — made in code by vinish.dev (ffmpeg tone generators)

## Font
- `fonts/title.woff2` — Black Ops One by James Grieshaber and Eben Sorkin, SIL Open Font License 1.1 (licence text in `fonts/OFL.txt`), https://fonts.google.com/specimen/Black+Ops+One — Latin subset.
