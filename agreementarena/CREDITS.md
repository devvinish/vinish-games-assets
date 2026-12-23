# Agreement Arena: credits and licences

Every file the game loads is listed here. Raw downloads stay in `englishgames/assets-src/`, which is git-ignored and never committed. At publish, `assets/` goes to `devvinish/vinish-games-assets/agreementarena/` with tag `agreementarena-v1`.

## Made in code for this game

- **Art:** the scoreboard hero prop, the cover floodlight beams and badge, the soccer balls (life icon, the balls on the spot, the table prop), the referee whistle, the chapter word tiles, stars, icons and the notebook are SVG/CSS in `src/js/02-art.js`, `src/js/02b-art.js`, `src/js/03b-pages.js` and `src/style.css`; the night stadium (stands, floodlights, boards, pitch, goal and net, the keeper, the scoreboard, the shot clock, the flying ball, sparks) is canvas drawing in `src/js/04-field.js`.
- **Felt texture:** `assets/img/felt_grain.png`, random fibres made with numpy.
- **Sounds:** `assets/snd/kick.mp3`, `goal.mp3`, `save.mp3`, `whistle.mp3`, `buzz.mp3` and `whoosh.mp3` are made with numpy by `tools/sounds.py`.
- **Music:** `assets/snd/music.mp3`, a 16 s stadium groove (120 BPM, stomp-stomp-clap, C, A minor, F, G), made with numpy by `tools/sounds.py`.

## Sound effects (CC0)

The book and menu sounds (`book_open`, `bubble`, `chime`, `click`, `page_flip`, `page_turn`, `page_turn2`, `pluck`, `pop`, `pop2`, `rollover`, `sparkle`, `swish`, `tada`, `wood_click`, `wood_ok`) are the English games' shared set from Freesound and Kenney, CC0 1.0 (see `englishgames/themes/CREDITS.md`).

## Textures (CC0)

| File | Source | Licence |
|---|---|---|
| `assets/img/paper_grain.jpg` | ambientCG **Paper001** (1K colour map), crop made grey, levelled and made tileable | CC0 1.0 |

## Fonts (SIL Open Font License 1.1, latin subset woff2 from Google Fonts)

- Lilita One: titles, the words on the balls, the scoreboard and the stadium pop-ups.
- Nunito: the sentences, buttons, labels and notes.

## Voice

The files `assets/snd/v_*.mp3` were made on this Mac with the open **Kokoro-82M** text-to-speech model (Apache 2.0), through `kokoro-onnx`: the chapter names and sentences in the af_heart voice, the coach in am_michael. The script is `tools/voices.py`. Generic coach lines (`v_p_*`, `v_l_*`) are shared by the Middle Grades games.
