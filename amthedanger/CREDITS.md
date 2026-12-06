# AM THE DANGER asset credits

Every model, animation and texture in `assets/models/` was built by `tools/pack.mjs` from the free packs below (joined, trimmed, re-textured and compressed for the game). Sounds have their own table in `CREDITS-sounds.md`.

| File(s) | What it is | Source pack | Author | Licence |
|---|---|---|---|---|
| `imp.glb`, `imp-skin2.webp`, `imp-skin3.webp` | the creature you play (the Imp) and its two later skins (recoloured from the pack's own texture) | Bestiary - Dungeon Monsters Kit (Standard), https://quaternius.com | Quaternius | Quaternius Asset License (QAL) v1.0, https://quaternius.com/license.html |
| `puglin.glb` | the thralls the creature raises (the Puglin) | Bestiary - Dungeon Monsters Kit (Standard), https://quaternius.com | Quaternius | Quaternius Asset License (QAL) v1.0 |
| `anims.glb` | 30 fight and movement clips on a bare skeleton | Universal Animation Library 1 and 2 (Standard), https://quaternius.com | Quaternius | CC0 1.0 |
| `militia_m.glb`, `militia_f.glb`, `ranger.glb`, `soldier.glb`, `knight.glb`, `lancer.glb`, `mage.glb`, `cleric.glb` | the army: bodies, heads and hair from Universal Base Characters (Standard); clothes and armour from Modular Character Outfits - Fantasy (Standard); weapons and shields from Medieval Weapons Pack and Fantasy Props MegaKit (Standard) | https://quaternius.com | Quaternius | CC0 1.0 |
| `horse.glb` | the lancers' horse, with its gallop, walk, idle and fall clips | "Horse" by Quaternius, https://poly.pizza/m/qvTrSG9pZF | Quaternius | CC0 1.0 |
| `kit.glb` (trees, rocks, bushes, grass) | scenery | Stylized Nature MegaKit (Standard), https://quaternius.com | Quaternius | CC0 1.0 |
| `kit.glb` (barrels, crates, banners, carts, wagon, torch, weapon stand, training dummy) | scenery | Fantasy Props MegaKit (Standard), https://quaternius.com | Quaternius | CC0 1.0 |
| `kit.glb` (walls, arch, roofs, chimney, fences, bricks) | scenery | Medieval Village MegaKit (Standard), https://quaternius.com | Quaternius | CC0 1.0 |
| `kit.glb` (`k-siege-*`: ballista, catapult, trebuchet and their wrecks) | the army's war machines | Castle Kit 2.0, https://kenney.nl/assets/castle-kit | Kenney | CC0 1.0 |
| `kit.glb` (`g-*`: pillars, columns, stone walls, crypt, altar, obelisk, fire basket, iron fence, debris, rocks) | scenery | Graveyard Kit, https://kenney.nl/assets/graveyard-kit | Kenney | CC0 1.0 |

Notes

- The Imp and the Puglin are (c) Quaternius and are used here under the Quaternius Asset License v1.0 as part of this game. They are not offered for reuse: that licence does not allow passing the models on as assets. Get them from https://quaternius.com.
- Everything else above is CC0 1.0 (public domain dedication); no credit is required, this table only records where each file came from.
- The spoken lines (`snd/voice.mp3`) were made on our own machine with the open Kokoro-82M speech model (Apache 2.0), voices `bm_lewis` and `am_onyx`; see `tools/voices.py`.
- three.js (MIT) is loaded from jsDelivr.
