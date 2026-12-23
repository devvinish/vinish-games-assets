# Punctuation Pro: credits and licences

Every file the game loads is listed here. Raw downloads stay in `englishgames/assets-src/`, which is git-ignored and never committed. At publish, `assets/` goes to `devvinish/vinish-games-assets/punctuationpro/` with tag `punctuationpro-v1`.

## Made in code for this game

- **Art:** the composing-stick hero prop, the cover's orange punctuation glyphs and type badge, the page (life) icon, the ink brayer and metal type sort table props, the chapter mark tiles, stars, icons and the notebook are SVG/CSS in `src/js/02-art.js`, `src/js/02b-art.js`, `src/js/03b-pages.js` and `src/style.css`; the press bed (letterpress blocks, roller track, press line, type case, the ink roller and its trail, sparks) is canvas drawing in `src/js/04-field.js`; the metal type tiles and the glowing gap are CSS.
- **Felt texture:** `assets/img/felt_grain.png`, random fibres made with numpy (from the Middle Grades base game).
- **Sounds:** `assets/snd/clack.mp3`, `slide.mp3`, `thunk.mp3`, `buzz.mp3`, `press.mp3` and `roll.mp3` are made with numpy by `tools/sounds.py`.
- **Music:** `assets/snd/music.mp3`, a 21.3 s jazzy print-shop loop (90 BPM, Dm7, G7, Cmaj7, A7: electric piano, walking bass, brushes), made with numpy by `tools/sounds.py`.

## Sound effects (CC0)

The book and menu sounds (`book_open`, `bubble`, `chime`, `click`, `page_flip`, `page_turn`, `page_turn2`, `pluck`, `pop`, `pop2`, `rollover`, `sparkle`, `swish`, `tada`, `wood_click`, `wood_ok`) are the English games' shared set from Freesound and Kenney, CC0 1.0 (see `englishgames/themes/CREDITS.md`).

## Textures (CC0)

| File | Source | Licence |
|---|---|---|
| `assets/img/paper_grain.jpg` | ambientCG **Paper001** (1K colour map), crop made grey, levelled and made tileable | CC0 1.0 |

## Fonts (SIL Open Font License 1.1, latin subset woff2 from Google Fonts)

- Lilita One: titles, the place numbers and the field pop-ups.
- Nunito: the sentences, buttons, labels and notes.
- The marks on the metal type tiles use the system serif (Georgia / Times New Roman); no font file is loaded for them.

## Voice

The `assets/snd/v_*.mp3` files were made on this Mac with the open **Kokoro-82M** text-to-speech model (Apache 2.0), through `kokoro-onnx`: the sentences and chapter names in the af_heart voice, the coach (rules, demo) in am_michael. The script is `tools/voices.py`. Generic coach lines (`v_p_*`, `v_l_*`) are shared by the Middle Grades games.
