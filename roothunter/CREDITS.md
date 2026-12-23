# Root Hunter: credits and licences

Every file the game loads is listed here. Raw downloads stay in `englishgames/assets-src/`, which is git-ignored and never committed. At publish, `assets/` goes to `devvinish/vinish-games-assets/roothunter/` with tag `roothunter-v1`. Nothing was downloaded for this game.

## Made in code for this game

- **Art:** the fossil-slab hero prop, the cover's ammonite imprint and badge, the lantern, the brush, the trowel and brush table props, the chapter root tiles, stars, icons and the notebook are SVG/CSS in `src/js/02-art.js`, `src/js/02b-art.js`, `src/js/03b-pages.js` and `src/style.css`; the dig site (rock layers, the ledge, the boulder, the soil squares, the fossils, the collection case, dust) is canvas drawing in `src/js/04-field.js`; the answer tags are CSS.
- **Felt texture:** `assets/img/felt_grain.png`, random fibres made with numpy (from the Middle Grades base game).
- **Sounds:** `assets/snd/brush.mp3`, `clink.mp3`, `crack.mp3`, `rumble.mp3` and `lamp.mp3` are made with numpy by `tools/sounds.py`; `buzz.mp3` and `whoosh.mp3` are the Middle Grades base game's (Figure Blast), also made with numpy.
- **Music:** `assets/snd/music.mp3`, a 21.3 s dig-site loop (90 BPM, D minor, B flat, F, C: marimba, hand drum, soft pad), made with numpy by `tools/sounds.py`.

## Sound effects (CC0)

The book and menu sounds (`book_open`, `bubble`, `chime`, `click`, `page_flip`, `page_turn`, `page_turn2`, `pluck`, `pop`, `pop2`, `rollover`, `sparkle`, `swish`, `tada`, `wood_click`, `wood_ok`) are the English games' shared set from Freesound and Kenney, CC0 1.0 (see `englishgames/themes/CREDITS.md`).

## Textures (CC0)

| File | Source | Licence |
|---|---|---|
| `assets/img/paper_grain.jpg` | ambientCG **Paper001** (1K colour map), crop made grey, levelled and made tileable | CC0 1.0 |

## Fonts (SIL Open Font License 1.1, latin subset woff2 from Google Fonts)

- Lilita One: titles, the roots on the fossils and tiles, the word answers and the field pop-ups.
- Nunito: the questions, meanings, buttons, labels and notes.

## Voice

The files `assets/snd/v_*.mp3` were made on this Mac with the open **Kokoro-82M** text-to-speech model (Apache 2.0), through `kokoro-onnx`: the questions, chapter names and answers in the af_heart voice, the coach (root rules, demo) in am_michael. The script is `tools/voices.py`. Generic coach lines (`v_p_*`, `v_l_*`) are shared by the Middle Grades games.
