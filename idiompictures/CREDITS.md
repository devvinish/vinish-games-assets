# Idiom Pictures: credits and licences

Every file the game loads is listed here. Raw downloads stay in `englishgames/assets-src/`, which is git-ignored and never committed. At publish, `assets/` goes to `devvinish/vinish-games-assets/idiompictures/` with tag `idiompictures-v1`.

## Made in code for this game

- **Characters and art:** Pip the bird (three faces: normal, happy, dizzy), the comic card and its flip, the "POW!" cover burst, the "WOW!" sticker and blue pencil on the table, the stopwatch, stars, hearts, ticks, crosses and icons are SVG and CSS in `src/js/02-art.js`, `src/js/03-book.js` and `src/style.css`. The coral halftone table, the yellow cover dots, the check band and the paper halftone are CSS gradients.
- **The funny idiom pictures** are put together from OpenMoji pictures (below) by `tools/words.py`: each idiom lists its parts with their place, size, turn and a small move (fall, bob, sway, spin...). The moves run in `src/js/04-panel.js`.
- **Sound effects made in code** (numpy, `tools/sfx.py`, then mp3 with ffmpeg): `flip.mp3` (the card turning over), `boing.mp3` (a wrong pick), `pow.mp3` (a picture popping up, a right pick), `tick.mp3` (the clock's last seconds), `zap.mp3` (the meaning appearing).
- **Felt texture:** `assets/img/felt_grain.png`, random fibres made with numpy.

## Pictures (CC BY-SA 4.0)

`assets/pics/pics.json` holds 199 pictures from **OpenMoji 15.1.0** (openmoji.org), "the open-source emoji and icon project": the parts of the 80 idiom pictures, the meaning pictures, the 10 chapter icons and a few extras. They were downloaded through jsDelivr npm and stripped of metadata by `tools/pics.py` (which also refuses any picture with text in it). OpenMoji is CC BY-SA 4.0, so the page credit names OpenMoji and its licence; the comic scenes built from them are shared under the same licence.

## Texture (CC0)

| File | Source | Licence |
|---|---|---|
| `assets/img/paper_grain.jpg` | ambientCG **Paper001** (1K colour map), crop made grey, levelled and made tileable | CC0 1.0 |

## Fonts (SIL Open Font License 1.1, latin subset woff2 from Google Fonts)

- Grandstander: titles.
- Fredoka: words, buttons and labels.
- Patrick Hand: Pip's speech bubbles.

## Voice

The files `assets/snd/v_*.mp3` were made on this Mac with the open **Kokoro-82M** text-to-speech model (Apache 2.0), through `kokoro-onnx`. The script is `tools/voices.py`.

- Teacher (`af_heart`, speed .9): the 10 chapter names (`v_c_*`), the 80 idioms (`v_i_*`), their sentences (`v_s_*`) and their four meanings each (`v_o_*`). "Nutshell" is read as "nut shell" so it does not come out as "nuch-ell".
- Pip (`af_bella`, pitched up 1.16): the "that would be funny" lines (`v_f_*`), 13 short coach lines (`v_p_*`) and 5 demo lines (`v_d_*`).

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
| sparkle.mp3 | Freesound 880771 "Sparkle Burst" | Qvantor | CC0 |
| swish.mp3 | Freesound 878248 "UI Hover Micro Swish" | Qvantor | CC0 |
| click.mp3 | Kenney **UI Audio**, click3.ogg | Kenney | CC0 |
| rollover.mp3 | Kenney **UI Audio**, rollover2.ogg | Kenney | CC0 |


Freesound page for each: `https://freesound.org/s/<id>/`. Kenney pack: kenney.nl/assets/ui-audio.

**Not listened to by a person yet.** The sounds and voice lines were checked by measurement only: length, level and peak.
