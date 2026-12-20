# Compound Crane: credits and licences

Every file the game loads is listed here. Raw downloads stay in `englishgames/assets-src/`, which is git-ignored and never committed. At publish, `assets/` goes to `devvinish/vinish-games-assets/compoundcrane/` with tag `compoundcrane-v1`.

## Made in code for this game

- **Characters and the site:** Pip the bird in his yellow hard hat (three faces: normal, happy, dizzy), the tower crane, its trolley, cable, hook and windsock, the word blocks, the tower floors, the hard hat and tape measure on the table, stars, hearts and icons are SVG and CSS in `src/js/02-art.js`, `src/js/03-book.js` and `src/style.css`. The blueprint table and grid paper are CSS gradients.
- **Sound effects made in code** (numpy, `tools/sfx.py`, then mp3 with ffmpeg): `clank.mp3` (a wrong block bumping steel), `snap.mp3` (two blocks locking), `whoosh.mp3` (the wind gust), `thud.mp3` (a floor landing on the tower), `winch.mp3` (the crane's winch motor).
- **Felt texture:** `assets/img/felt_grain.png`, random fibres made with numpy.

## Word pictures (CC BY-SA 4.0)

`assets/pics/pics.json` holds 111 pictures from **OpenMoji 15.1.0** (openmoji.org), "the open-source emoji and icon project": 100 compound-word pictures, 10 chapter icons and the crane. They were downloaded through jsDelivr npm and stripped of metadata by `tools/pics.py`; `tools/words.py` lists the code for each word. OpenMoji is CC BY-SA 4.0, so the page credit names OpenMoji and its licence.

## Textures (CC0)

| File | Source | Licence |
|---|---|---|
| `assets/img/wood_gray.jpg` | ambientCG **Wood049** (1K colour map), made grey, brightened and softened | CC0 1.0 |
| `assets/img/paper_grain.jpg` | ambientCG **Paper001** (1K colour map), crop made grey, levelled and made tileable | CC0 1.0 |

## Fonts (SIL Open Font License 1.1, latin subset woff2 from Google Fonts)

- Grandstander: titles.
- Fredoka: words, buttons and labels.
- Patrick Hand: Pip's speech bubbles.

## Voice

The files `assets/snd/v_*.mp3` were made on this Mac with the open **Kokoro-82M** text-to-speech model (Apache 2.0), through `kokoro-onnx`. The script is `tools/voices.py`.

- Teacher (`af_heart`, speed .9): the 10 chapter names (`v_c_*`) and every word on a block and every compound word (`v_w_*`). "Bow" is given as phonemes so it rhymes with "snow".
- Pip (`af_bella`, pitched up): 15 short coach lines (`v_p_*`) and 5 demo lines (`v_d_*`).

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
| chime.mp3 | Freesound 879801 "Celesta Chime Descending" | Qvantor | CC0 |
| tada.mp3 | Freesound 397354 "Tada Fanfare F" | plasterbrain | CC0 |
| wood_click.mp3 | Freesound 878238 "UI Click Wooden" | Qvantor | CC0 |
| wood_ok.mp3 | Freesound 822568 "User Interface Elegant Wooden Confirmation Sound" | qubodup | CC0 |
| swish.mp3 | Freesound 878248 "UI Hover Micro Swish" | Qvantor | CC0 |
| click.mp3 | Kenney **UI Audio**, click3.ogg | Kenney | CC0 |
| rollover.mp3 | Kenney **UI Audio**, rollover2.ogg | Kenney | CC0 |
| error.mp3 | Kenney **Interface Sounds**, error_004.ogg | Kenney | CC0 |


Freesound page for each: `https://freesound.org/s/<id>/`. Kenney packs: kenney.nl/assets/ui-audio and kenney.nl/assets/interface-sounds.

**Not listened to by a person yet.** The sounds and voice lines were checked by measurement only: length, level and peak.
