# Peekamob assets: sources and licences

## Sounds and music (Freesound, Creative Commons 0)

Cut, levelled and converted to MP3 by `tools/sounds.py`. Every source page was checked to say CC0.

| File | Freesound sound | What it is used for |
|---|---|---|
| snd/pop.mp3 | https://freesound.org/s/741368/ | a letter meerkat pops up / is picked (Mish7913, Cartoon Pop) |
| snd/pop2.mp3 | https://freesound.org/s/878245/ | a slot fills (Qvantor, UI Bubble Pop) |
| snd/hop.mp3 | https://freesound.org/s/540790/ | a meerkat hops (magnuswaker, Boing 2) |
| snd/ding.mp3 | https://freesound.org/s/538147/ | a new word (Fupicat, Correct Bell) |
| snd/combo.mp3 | https://freesound.org/s/878602/ | a quick find, combo (Qvantor, Success Vibraphone Triad) |
| snd/nope.mp3 | https://freesound.org/s/423168/ | not a word / already found (plasterbrain, Cartoon UI Back/Cancel) |
| snd/fanfare.mp3 | https://freesound.org/s/521639/ | round won (Fupicat, WinBrass) |
| snd/banjo.mp3 | https://freesound.org/s/521640/ | every word found (Fupicat, WinBanjo) |
| snd/lose.mp3 | https://freesound.org/s/456962/ | round lost (FunWithSound, Failure Drum Sound Effect 1) |
| snd/yay.mp3 | https://freesound.org/s/521900/ | cheer (MrFossy, Voice_Child_WowCelebration) |
| snd/whoosh.mp3 | https://freesound.org/s/877976/ | mix the letters (Qvantor, Swish Swipe Short) |
| snd/snore.mp3 | https://freesound.org/s/528254/ | asleep (LilMati, Sleep) |
| snd/tick.mp3 | https://freesound.org/s/692828/ | the last ten seconds (hollandm, Woodblock-soft) |
| snd/click.mp3 | https://freesound.org/s/506545/ | buttons (LilMati, Pop 02) |
| snd/yay2.mp3 | https://freesound.org/s/521900/ | a second child's cheer, another cut of the same recording (MrFossy, Voice_Child_WowCelebration) |
| snd/music-dune.mp3 | https://freesound.org/s/575759/ | Sunny Dune music loop ("Rabbit Bop", code_box) |
| snd/music-beach.mp3 | https://freesound.org/s/830500/ | Beach music loop ("A Ukulele Tune", shaunhillyard) |
| snd/music-snow.mp3 | https://freesound.org/s/848396/ | Snowy Hill music loop ("joyful bells - 120bpm", solarpsychedelic) |
| snd/music-garden.mp3 | https://freesound.org/s/826622/ | Evening Garden music loop ("Memories of a sweet summer (loop)", xkeril) |

## Font

- `fonts/title.woff2`: Fredoka Bold, a subset of the letters the game uses. SIL Open Font License 1.1, see `fonts/OFL-Fredoka.txt`.

## Word list

- `dict/words.json`: made by `tools/words.py` from the ENABLE word list (public domain), sorted with the SCOWL word lists
  (Kevin Atkinson; permission notice in `dict/SOURCE.md`) and word counts from public-domain children's books on Project Gutenberg.
  Words a children's game must not use were removed with `tools/blocklist.txt`. Details in `dict/SOURCE.md`.

## Made in code

The meerkats, the four worlds, the letter signs, the answer boxes, the confetti and every other picture are drawn in code by the game.
