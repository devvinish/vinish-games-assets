# JOLLYHEARTH credits

Everything not listed here was made for this game: the town of Jollyhearth and its market, the stalls, the four rooms, the
code-made decorations (baubles, stars, tree lights, tinsel, garlands, curtains, candles, treats, rugs, train set...), the
characters (Santa, the elves, the townsfolk, the boy and girl), the wish letters, the card frames, the video tour and the code.

## Models
- **Holiday Kit** by Kenney (kenney.nl), CC0 1.0: trees, presents, stockings, wreaths, snowmen, reindeer, lanterns,
  candy canes, sleigh and other holiday props, recoloured for each product. `assets/models/holiday.glb`
- **Furniture Kit** by Kenney (kenney.nl), CC0 1.0: sofas, chairs, tables, shelves, lamps, plants, rugs, beds and other
  furniture. `assets/models/furniture.glb`
- **Animations**: Adobe Mixamo motion capture clips (idle, walk, run, wave, cheer, talk, dance and others), used under the
  Mixamo terms and retargeted onto our own code-built characters. `assets/models/anims.glb` (shared with RUCKUSVILLE)

## Textures
- Poly Haven (polyhaven.com), CC0: snow_02 (`tex/snow.jpg`), red_brick_03 (`tex/brick.jpg`), cobblestone_floor_08
  (`tex/cobbles.jpg`), wood floor (`tex/floor.jpg`), rough wood (`tex/wood.jpg`), all scaled down to 512 px.

## Sounds (Freesound.org, CC0 1.0)
Freesound ids: 108278, 453763, 223344, 847351, 478601, 541360, 202230, 850097, 462094, 545238, 511485, 879801, 211624,
757206, 218323, 346321, 881374, 173932, 611113, 271010, 334201, 451730, 462362, 423799, 877983, 640586, 353105, 878604,
635665, 731261, 140393, 378059, 830195
(cash register, coins, sleigh bells, jingle, pops, sparkles, twinkles, chimes, wand, footsteps in snow, door, fire crackle,
winter wind, market crowd, bells, camera shutter, paper and envelope, applause, whoosh, boing, fanfare). Cut, trimmed and
levelled by us with `tools/sndcut.py`.
- `snd/ui_click.mp3`, `snd/ui_ok.mp3`: our own sounds from the vinish.dev sound effects library.

## Voices
- Santa, the elves and the kids are spoken by **Kokoro-82M** (Apache 2.0, hexgrad), run on our own machine with
  kokoro-onnx (MIT); lines written for this game. `tools/voices.py` -> `snd/v_*.mp3`

## Music
- Our own arrangements and synthesised performances (`tools/music.py`) of public-domain carols: Jingle Bells (James Lord
  Pierpont, 1857), We Wish You a Merry Christmas (traditional English) and Deck the Halls (traditional Welsh). No recordings
  by anyone else are used. `music/menu.mp3`, `music/market.mp3`, `music/home.mp3`, `music/finale.mp3`

## Fonts (SIL Open Font License 1.1, subset to woff2)
- Mountains of Christmas by Tart Workshop (`font/xmas.woff2`)
- Fredoka by Milena Brandão (`font/fredoka.woff2`)
- Lilita One by Juan Montoreano (`font/lilita.woff2`)

## Code
- three.js (MIT), loaded from jsDelivr.
- mp4-muxer by Vanilagy (MIT), loaded from jsDelivr only when a video is made.
