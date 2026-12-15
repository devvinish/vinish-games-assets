# Combuzzle word list

`words.json` is made by `tools/words.py` in the game's source from these sources:

- **Valid words:** the ENABLE word list ("Enhanced North American Benchmark LExicon", version enable1), which its authors
  placed in the public domain. Words of 4 letters or more with at most 7 different letters.
- **Real, current words:** a word is kept only if it is also in SCOWL (Spell Checker Oriented Word Lists) up to size 60
  (American or British spelling). SCOWL size 35 and below marks the everyday words used for hints, the Daily Hive goal and
  the puzzle choice. SCOWL is Copyright 2000-2018 by Kevin Atkinson.
  Permission to use, copy, modify, distribute and sell these word lists, the associated scripts, the output created from
  the scripts, and its documentation for any purpose is hereby granted without fee, provided that the above copyright
  notice appears in all copies and that both that copyright notice and this permission notice appear in supporting
  documentation. Kevin Atkinson makes no representations about the suitability of this array for any purpose. It is
  provided "as is" without express or implied warranty.
- **Family filter:** our own list of offensive words (tools/blocklist.txt). Those words are not in this file at all.

The 10 gardens and the daily pool (letter sets with no S, each with at least one everyday word using all seven letters and
18 to 70 everyday answers) are chosen by the same tool; test/engine-test.mjs checks them.
