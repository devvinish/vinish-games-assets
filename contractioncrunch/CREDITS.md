# Contraction Crunch: credits and licences

Every file the game loads is listed here. Raw downloads stay in `englishgames/assets-src/`, which is git-ignored and never committed. At publish, `assets/` goes to `devvinish/vinish-games-assets/contractioncrunch/` with tag `contractioncrunch-v1`.

## Made in code for this game

- **Characters and props:** Pip the bird in his juice-bar cap with a glass of juice, the fruit press (beam, posts, screw, brass wheel, pressing board, tray and spout), the pressure gauge, the word fruits, the juice glass, the orange slice, lemon slice and grapes on the table, the juice press on the cover, stars, hearts and icons are SVG in `src/js/02-art.js`, `src/markup.html` and CSS. Juice drops, the SPLAT sticker and the drifting citrus slices behind the cover are HTML, CSS and canvas.
- **Felt texture:** `assets/img/felt_grain.png`, random fibres made with numpy.
- **Sound effects made in code** by `tools/sfx.py` (numpy, then ffmpeg): `squish.mp3` (the press crunching the fruit), `splat.mp3` (fruit squashed when time runs out), `boing.mp3` (a wrong pick), `creak.mp3` (the screw turning), `pour.mp3` (juice into the glass), `roll.mp3` (fruit rolling in), `tick.mp3` (the last three seconds), `ding.mp3` (a right answer).

## Pictures (CC BY-SA 4.0)

`assets/pics/pics.json` holds 10 pictures from **OpenMoji 15.1.0** (openmoji.org), "the open-source emoji and icon project": one sticker per chapter. The words themselves have no pictures (don’t, it’s and you’re cannot be drawn without text). They were downloaded through jsDelivr npm and stripped of metadata by `tools/pics.py`; `tools/words.py` lists the code for each chapter. OpenMoji is CC BY-SA 4.0, so the page credit names OpenMoji and its licence.

## Texture (CC0)

| File | Source | Licence |
|---|---|---|
| `assets/img/paper_grain.jpg` | ambientCG **Paper001** (1K colour map), crop made grey, levelled and made tileable | CC0 1.0 |

## Fonts (SIL Open Font License 1.1, latin subset woff2 from Google Fonts)

- Grandstander: titles, the words on the fruits and the answer buttons (its curly apostrophe U+2019 is in the latin subset).
- Fredoka: buttons and labels.
- Patrick Hand: handwriting (Pip's bubble, the results message).

## Voice

The `assets/snd/v_*.mp3` files (111 questions, 54 turned-round questions for Champion, 111 answers, 10 chapter intros, 14 lines for Pip and 5 demo lines) were made on this Mac with the open **Kokoro-82M** text-to-speech model (Apache 2.0), through `kokoro-onnx`. The script is `tools/voices.py`.

- Teacher (`af_heart`, speed .9): the chapter intros, the questions and the answers with their long forms.
- Pip (`af_bella`, pitched up 1.16): the coach's short words and the demo.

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
| swish.mp3 | Freesound 878248 "UI Hover Micro Swish" | Qvantor | CC0 |
| click.mp3 | Kenney **UI Audio**, click3.ogg | Kenney | CC0 |
| rollover.mp3 | Kenney **UI Audio**, rollover2.ogg | Kenney | CC0 |

Freesound page for each: `https://freesound.org/s/<id>/`. Kenney pack: kenney.nl/assets/ui-audio.

**Not listened to by a person yet.** The sounds and voice lines were checked by measurement only: length, level and peak.
