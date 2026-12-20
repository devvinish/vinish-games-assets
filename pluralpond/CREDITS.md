# Plural Pond: credits and licences

Every file the game loads is listed here. Raw downloads stay in `englishgames/assets-src/`, which is git-ignored and never committed. At publish, `assets/` goes to `devvinish/vinish-games-assets/pluralpond/` with tag `pluralpond-v1`.

## Made in code for this game

- **Characters and props:** Pip the bird, the fish, the bucket, the boat, the lily pads and flowers, stars, hearts, icons and the notebook are SVG in `src/js/02-art.js`, canvas drawing in `src/js/04-field.js`, and CSS (the pond table pattern is an SVG in the theme block of `src/style.css`).
- **Felt texture:** `assets/img/felt_grain.png`, random fibres made with numpy.
- **Sounds:** `assets/snd/splash.mp3` and `assets/snd/plop.mp3` are filtered noise and sine sweeps made with numpy by `tools/sounds.py`.

## Word pictures (CC BY-SA 4.0)

`assets/pics/pics.json` holds 92 pictures from **OpenMoji 15.1.0** (openmoji.org), "the open-source emoji and icon project": 82 word pictures and 10 chapter icons. They were downloaded through jsDelivr npm and stripped of metadata by `tools/pics.py`, which lists the code for each word. OpenMoji is CC BY-SA 4.0, so the page credit names OpenMoji and its licence.

## Textures (CC0)

| File | Source | Licence |
|---|---|---|
| `assets/img/paper_grain.jpg` | ambientCG **Paper001** (1K colour map), crop made grey, levelled and made tileable | CC0 1.0 |

## Fonts (SIL Open Font License 1.1, latin subset woff2 from Google Fonts)

- Grandstander: titles, words and the fish labels.
- Fredoka: buttons and labels.
- Patrick Hand: handwriting.

## Voice

The 192 files `assets/snd/v_*.mp3` were made on this Mac with the open **Kokoro-82M** text-to-speech model (Apache 2.0), through `kokoro-onnx`. The script is `tools/voices.py`.

- Teacher (`af_heart`, speed 0.9): chapter names, "One mouse." and "Two mice." for every word.
- Pip (`af_bella`, pitched up 1.16): coach lines and the demo.

## Sound effects (CC0)

All of these were cut and level-matched by `englishgames/tools/sounds.py` (copied from the theme samples).

| File | Source | Author | Licence |
|---|---|---|---|
| page_turn.mp3 | Freesound 397550 "Page Turn 03" | LilMati | CC0 |
| page_turn2.mp3 | Freesound 630019 "Singular Page Turn" | Flem0527 | CC0 |
| page_flip.mp3 | Freesound 144110 "Page Turn 1" | gfrog | CC0 |
| book_open.mp3 | Freesound 393844 "Book_open" | envirOmaniac2 | CC0 |
| pop.mp3 | Freesound 878245 "UI Bubble Pop" | Qvantor | CC0 |
| pop2.mp3 | Freesound 253956 "Bubble Pop" | Mafon2 | CC0 |
| bubble.mp3 | Freesound 411462 "Bubble Pop" | TheBuilder15 | CC0 |
| sparkle.mp3 | Freesound 880771 "Sparkle Burst" | Qvantor | CC0 |
| tada.mp3 | Freesound 397354 "Tada Fanfare F" | plasterbrain | CC0 |
| wood_click.mp3 | Freesound 878238 "UI Click Wooden" | Qvantor | CC0 |
| wood_ok.mp3 | Freesound 822568 "User Interface Elegant Wooden Confirmation Sound" | qubodup | CC0 |
| swish.mp3 | Freesound 878248 "UI Hover Micro Swish" | Qvantor | CC0 |
| click.mp3 | Kenney **UI Audio**, click3.ogg | Kenney | CC0 |
| rollover.mp3 | Kenney **UI Audio**, rollover2.ogg | Kenney | CC0 |
| pluck.mp3 | Kenney **Interface Sounds**, pluck_002.ogg | Kenney | CC0 |
| glass.mp3 | Kenney **Interface Sounds**, glass_002.ogg | Kenney | CC0 |
| error.mp3 | Kenney **Interface Sounds**, error_004.ogg | Kenney | CC0 |

Freesound page for each: `https://freesound.org/s/<id>/`. Kenney packs: kenney.nl/assets/ui-audio and kenney.nl/assets/interface-sounds.

**Not listened to by a person yet.** The sounds and voice lines were checked by measurement only: length, level, peak and speaking rate (`tools/vdur.py`).
