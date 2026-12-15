# COMBUZZLE assets

Everything here is free to use. Files are in the public repo devvinish/vinish-games-assets under combuzzle/.

## Word list (dict/words.json)
See dict/SOURCE.md: ENABLE (public domain) checked against SCOWL (Kevin Atkinson, permissive licence), with offensive words removed.

## Sounds and music (snd/), all CC0 1.0 (public domain) from Freesound.org
Cut, faded and levelled by tools/sounds.py.

| File | What it is for | Freesound sound | Author |
|---|---|---|---|
| tap.mp3 | a letter tile is pressed | [SingleKnock_Wood](https://freesound.org/s/742356/) | NoisyRedFox |
| block.mp3 | a stinger hits a hornet, menu buttons | [wood_block.ogg](https://freesound.org/s/555545/) | stwime |
| shuffle.mp3 | the tiles are shuffled | [scrabble.wav: wooden tiles in a bag](https://freesound.org/s/131229/) | moxobna |
| drip.mp3 | a honey cell fills | [Quick Water Droplet, played slower](https://freesound.org/s/792931/) | qubodup |
| plop.mp3 | a letter goes back, a hornet falls | [Fine Water Drop](https://freesound.org/s/792927/) | qubodup |
| good.mp3 | a word is accepted | [Cartoon Wink Ting](https://freesound.org/s/882268/) | Qvantor |
| great.mp3 | a word of 6+ letters | [Secret Found](https://freesound.org/s/878622/) | Qvantor |
| swarm.mp3 | a swarm word with all 7 letters | [Level Up Magic Harp](https://freesound.org/s/878598/) | Qvantor |
| comb.mp3 | the hive is full: a golden comb | [Achievment Chimes.wav](https://freesound.org/s/635665/) | LaurenPonder |
| harp.mp3 | the champion payoff and new ranks | [Good answer harp glissando.wav](https://freesound.org/s/610703/) | oggraphics |
| sparkle.mp3 | a hint | [Whoosh Magic Sparkle](https://freesound.org/s/877981/) | Qvantor |
| buzz.mp3 | a bee flies off | [Bee Buzz 2](https://freesound.org/s/582684/) | AKkingStudio |
| bees.mp3 | many bees take off: the swarm | [Bees buzzing 1](https://freesound.org/s/528935/) | fthgurdy |
| hornet.mp3 | a hornet coming at the hive, its volume follows the nearest hornet | [wasp_buzzing_around.wav](https://freesound.org/s/392458/) | KevinHilt |
| amb-garden.mp3 | birds and bees in the garden, under the music | [Garden Ambience with BEES](https://freesound.org/s/484371/) | neilraouf |
| music-garden.mp3 | music on the menu and in the gardens | [Acoustic Guitar and Keys - Plains Soundtrack](https://freesound.org/s/449812/) | TheWandermiles |
| music-daily.mp3 | music in the daily puzzle | [Hilltop_music box_loop.wav](https://freesound.org/s/696033/) | BeroundSound |
| music-hornet.mp3 | music in Hornet Raid, played a little faster | [Acoustic Guitar Fingering in D at 80bpm loopable](https://freesound.org/s/615550/) | ceottaki |

## Wood textures (tex/), CC0 1.0 from Poly Haven (polyhaven.com)
| File | Poly Haven texture |
|---|---|
| oak.webp | oak_veneer_01 |
| walnut.webp | natural_walnut_veneer |
| cherry.webp | cherry_veneer |
| maple.webp | white_maple_veneer |

Colour maps at 1k, resized to 768 px WebP by tools/tex.mjs; the game tints them.

## Font (fonts/)
Lilita One by Juan Montoreano, SIL Open Font License 1.1 (fonts/OFL-LilitaOne.txt). Subset to the characters the game uses by tools/fonts.py.

## Made in code
The bees, hornets, gardens, honeycomb board, tiles, hive and skep are drawn by the game's own code.
