# GLIMHOLM: asset credits

Every file here comes from outside sources that allow free commercial use. All are Creative Commons Zero (CC0, public domain dedication): no attribution is required, it is given anyway.

## Block textures, icons, items

`tex/gh-blocks.png` and `tex/gh-icons.png` are built by `tools/atlas.mjs` from:

- **Voxel Pack** by Kenney (https://kenney.nl/assets/voxel-pack), CC0 1.0. Tiles (grass, dirt, sand, stone, bricks, wood, trunks, leaves, glass, ores, oven, track, plants, wheat, cotton) and item pictures (seed, wheat, ore pieces, hammer, picks).
  Some tiles are recoloured for the game's palette (blossom leaves, paint blocks, thatch), and a few are put together in the tool from plain shapes (lantern, Great Lamp, the two flowers, garden soil, the glowbud star).

## Villagers, pets and animals

`models/gh-folk.glb` is packed by `tools/models.mjs` (meshopt compressed, a few animations kept per model) from:

- **Blocky Characters** by Kenney (https://kenney.nl/assets/blocky-characters), CC0 1.0. Eleven characters (a, b, c, e, f, i, j, k, m, n, p).
- **Cube Pets** by Kenney (https://kenney.nl/assets/cube-pets), CC0 1.0. Dog, cat, fox, bunny, panda, penguin, chick, pig, cow, crab, deer, bee, parrot, fish.

## Sounds

`snd/gh-sfx.mp3` is cut and packed by `tools/sounds.py` from:

- **Impact Sounds** by Kenney (https://kenney.nl/assets/impact-sounds), CC0 1.0: block hits, breaks, placing, footsteps, landing.
- **Interface Sounds** by Kenney (https://kenney.nl/assets/interface-sounds), CC0 1.0: pick-up, clicks, bag open and close, making, belt tick, "cannot" sound, pet chirp.
- **Music Jingles** by Kenney (https://kenney.nl/assets/music-jingles), CC0 1.0: job done (Steel 07), lamp lit (Steel 03), villager arrives (Pizzicato 07).
- Freesound, all CC0 1.0:
  - "GLEAM-GLOW-SFX-CHIME.wav" by newagesoup, https://freesound.org/s/351408/ (glowbud)
  - "Sparkle Burst" by Qvantor, https://freesound.org/s/880771/ (job done sparkle)
  - "water splash 2" by swordofkings128, https://freesound.org/s/398039/ (splash)
  - "Small Puddle Splash" by Robo9418, https://freesound.org/s/841834/ (small splash)
  - "Fireworks" by TILE_SFX, https://freesound.org/s/861265/ (three single bursts)
  - "Gentle Ocean Waves Loop" by kkenny101, https://freesound.org/s/852826/ (sea)
  - "2023 Spring Birds (loop)" by hargissssound, https://freesound.org/s/683566/ (daytime birds)
  - "Ambiance_Nature_Night_Cricket_Calm_Loop_Stereo.wav" by Nox_Sound, https://freesound.org/s/637083/ (night crickets)

## Villager voices

`snd/voice/*.mp3` (30 short lines: `a0-a9` the job each villager asks for, `t0-t9` their thanks, `o0-o9` their own line) are made by `tools/voices.py` from the text in `src/lines.json` with the open **Kokoro-82M** text-to-speech model by hexgrad (https://huggingface.co/hexgrad/Kokoro-82M, Apache License 2.0), run with kokoro-onnx (https://github.com/thewh1teagle/kokoro-onnx, MIT). These are computer-made voices, not recordings of people. One model voice per villager: Odo bm_george, Juno af_heart, Brann am_michael, Mira bf_emma, Tuck am_fenrir, Wren bm_fable, Hale am_puck, Sol af_bella, Fenn bm_lewis, Pim am_liam.

## Music

All from OpenGameArt, CC0 1.0, loudness evened out by `tools/sounds.py`:

- `snd/gh-day.mp3`: "Happy Ukelele Island Surfing Theme" by Tarush Singhal, https://opengameart.org/content/happy-ukelele-island-surfing-theme
- `snd/gh-night.mp3`: "A Small Fire Will Do (Calming Loop)" by isaiah658, https://opengameart.org/content/a-small-fire-will-do-calming-loop
- `snd/gh-menu.mp3`: "Seaside Village" by KarateStudios, https://opengameart.org/content/seaside-village

## Code

three.js r170 (MIT), loaded from jsDelivr.
