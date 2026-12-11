# Word Tiles word list

`words.bin` is a packed word graph (DAWG) made by `tools/dict.py` in the game's source from these sources:

- **Valid words:** the ENABLE word list ("Enhanced North American Benchmark LExicon", version enable1),
  which its authors placed in the public domain. Words of 2 to 13 letters are kept (the board is 13 x 13): 160,232 words.
- **Common words** (the vocabulary of the Easy computer player): ENABLE words of up to 8 letters seen at least
  three times in 26 public-domain novels from Project Gutenberg. Only the word counts were used; no text is shipped.
- **Offensive words:** our own short list. Those words stay playable for people, but the computer players never play them.

No copyrighted tournament word list was used.
