# Story Sleuth: credits and licences

Every file the game loads is listed here. Raw downloads stay in `englishgames/assets-src/`, which is git-ignored and never committed. At publish, `assets/` goes to `devvinish/vinish-games-assets/storysleuth/` with tag `storysleuth-v1`.

## Made in code for this game

- **Characters and the desk:** Pip the bird detective in a checked deerstalker hat (three faces: normal, happy, dizzy), the manila case folder and its sheet, the clue stamps and the case board, the magnifiers, the pocket watch, the magnifier and notepad on the desk, the stitched magnifier and paw prints on the cover, stars and icons are SVG and CSS in `src/js/02-art.js`, `src/js/03-book.js` and `src/style.css`. The walnut desk is the wood texture below under CSS colour.
- **The ten mystery stories, their sixty questions and answers** were written for this game (`tools/words.py`, checked by `python3 tools/words.py`).
- **Sound effects made in code** (numpy, `tools/sfx.py`, then mp3 with ffmpeg): `stamp.mp3` (a rubber stamp landing a clue), `tick.mp3` (the clock running out), `paper.mp3` (a new part of the story sliding into the folder), `hmm.mp3` (a gentle two-note "not quite" after a slip).
- **Felt texture:** `assets/img/felt_grain.png`, random fibres made with numpy.

## Case pictures (CC BY-SA 4.0)

`assets/pics/pics.json` holds 12 pictures from **OpenMoji 15.1.0** (openmoji.org), "the open-source emoji and icon project": one sticker for each of the 10 cases, the dog of Pip's mini demo case and a magnifier. They were downloaded through jsDelivr npm and stripped of metadata by `tools/pics.py`; `tools/words.py` lists the code for each case. OpenMoji is CC BY-SA 4.0, so the page credit names OpenMoji and its licence.

## Textures (CC0)

| File | Source | Licence |
|---|---|---|
| `assets/img/wood_gray.jpg` | ambientCG **Wood049** (1K colour map), made grey, brightened and softened | CC0 1.0 |
| `assets/img/paper_grain.jpg` | ambientCG **Paper001** (1K colour map), crop made grey, levelled and made tileable | CC0 1.0 |

## Fonts (SIL Open Font License 1.1, latin subset woff2 from Google Fonts)

- Grandstander: titles.
- Fredoka: the story, questions, answers, buttons and labels.
- Patrick Hand: Pip's speech bubbles.

## Voice

The files `assets/snd/v_*.mp3` were made on this Mac with the open **Kokoro-82M** text-to-speech model (Apache 2.0), through `kokoro-onnx`. The script is `tools/voices.py`.

- Teacher (`af_heart`, speed .9): the 10 case names (`v_c_*`), every story sentence (`v_s_*`), question (`v_q_*`), answer (`v_o_*`) and case solution (`v_x_*`), and the demo's mini case. "Mr." and "Mrs." are spoken as "Mister" and "Missus" so there is no pause after the dot.
- Pip (`af_bella`, pitched up): 14 short coach lines (`v_p_*`) and 5 demo lines (`v_d_*`).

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
