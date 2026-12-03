# THWACKET asset credits

Everything in `assets/` comes from CC0 (public domain) sources, except the commentary, which was written and made for this game (see the end). No attribution is required for the CC0 parts; it is given here anyway.

## Player model and animations

- `models/tw-player.glb`: built from Quaternius' **Universal Base Characters** (body) and **Universal Animation Library** (idle, walk, jog, sprint, jump and the other clips), both CC0, https://quaternius.com. The clips were retargeted to the one body, trimmed and packed with meshopt; kits, pads, gloves, helmets and hats are drawn by the game's own code.

## Skies and ground textures

- `textures/sky-day.webp`, `sky-dusk.webp`, `sky-night.webp`: Poly Haven HDRI skies (Kloofendal 48d Partly Cloudy, Qwantani Dusk 2 and Qwantani Night, all "puresky"), CC0, https://polyhaven.com. Tone-mapped and resized by `tools/tex.mjs`.
- `textures/grass.webp`, `textures/pitch.webp`: Poly Haven ground textures (Sparse Grass and Park Sand), CC0, https://polyhaven.com. Recoloured and resized by `tools/tex.mjs`.

## Sounds

See `CREDITS-sounds.md`: 19 recordings from Freesound and OpenGameArt, every one CC0, with the page link for each.

## Commentary

`snd/voice.mp3`: 68 short commentary lines written for this game (`src/voice-lines.json` in the game source) and spoken by the open Kokoro-82M text-to-speech model (Apache 2.0, voice `bm_george`), made ahead of time on our own machine with `tools/voices.py`. No speech model runs in the game.
