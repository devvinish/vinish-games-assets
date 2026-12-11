# Letter Grid word list

`words.bin` is a packed word graph (DAWG) made by `tools/dict.py` in the game's source from these sources:

- **Valid words:** the ENABLE word list ("Enhanced North American Benchmark LExicon", version enable1), which its authors placed
  in the public domain. Words of 3 to 16 letters are kept: 170,097 words.
- **Offensive words** are taken out completely, by our own short list (301 words): they are not valid, the computer players
  never find them and they never show in a grid's word list.
- **How common a word is** (the computer players' vocabulary): how often it appears in 26 public-domain novels from
  Project Gutenberg. Only the word counts were used; no text is shipped. Common: seen at least 3 times (24,860 words);
  familiar: at least 40 times (5,733 words).

No copyrighted tournament word list was used.
