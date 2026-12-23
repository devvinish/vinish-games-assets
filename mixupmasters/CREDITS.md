# Mix-Up Masters: credits and licences

Every file the game loads is listed here. Raw downloads stay in `englishgames/assets-src/`, which is git-ignored and never committed. At publish, `assets/` goes to `devvinish/vinish-games-assets/mixupmasters/` with tag `mixupmasters-v1`.

## Made in code for this game

- **Art:** the comic-panel hero prop, the cover's red burst and speed lines, the bomb life icon, the ink pen and ZAP badge table props, the chapter number bursts, stars, icons and the notebook are SVG/CSS in `src/js/02-art.js`, `src/js/02b-art.js`, `src/js/03b-pages.js` and `src/style.css`; the fuse panel (halftone, speed lines, the speakers, the fuse and its spark, the bomb, the POW and BOOM bursts) is canvas drawing in `src/js/04-field.js`; the speech balloon and the word buttons are CSS.
- **Felt texture:** `assets/img/felt_grain.png`, random fibres made with numpy.
- **Sounds:** `assets/snd/fuse.mp3`, `pow.mp3`, `boom.mp3`, `buzz.mp3`, `swish2.mp3` and `balloon.mp3` are made with numpy by `tools/sounds.py`.
- **Music:** `assets/snd/music.mp3`, a 16 s comic-strip loop (120 BPM, C, A minor, F, G), made with numpy by `tools/sounds.py`.

## Sound effects (CC0)

The book and menu sounds (`book_open`, `bubble`, `chime`, `click`, `page_flip`, `page_turn`, `page_turn2`, `pluck`, `pop`, `pop2`, `rollover`, `sparkle`, `swish`, `tada`, `wood_click`, `wood_ok`) are the English games' shared set from Freesound and Kenney, CC0 1.0 (see `englishgames/themes/CREDITS.md`).

## Textures (CC0)

| File | Source | Licence |
|---|---|---|
| `assets/img/paper_grain.jpg` | ambientCG **Paper001** (1K colour map), crop made grey, levelled and made tileable | CC0 1.0 |

## Fonts (SIL Open Font License 1.1, latin subset woff2 from Google Fonts)

- Lilita One: titles, the word buttons, the speaker names and the POW bursts.
- Nunito: the lines, buttons, labels and notes.

## Voice

The `assets/snd/v_*.mp3` files were made on this Mac with the open **Kokoro-82M** text-to-speech model (Apache 2.0), through `kokoro-onnx`: the lines in the af_heart voice (each line three ways: with a pause at the gap, with the right word, with the wrong word), the coach in am_michael. The script is `tools/voices.py`. Generic coach lines (`v_p_*`, `v_l_*`) are shared by the Middle Grades games.
