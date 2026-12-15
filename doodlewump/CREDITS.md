# Doodlewump assets: sources and licences

## Sounds and music (Freesound, Creative Commons 0)

Cut, levelled and converted to MP3 by `tools/sounds.py`. Every source page was checked to say CC0.

| File | Freesound sound | What it is used for |
|---|---|---|
| snd/tick.mp3 | https://freesound.org/s/534094/ | the clock in the last ten seconds (pbimal, clock-tick-01) |
| snd/buzzer.mp3 | https://freesound.org/s/164090/ | time is up (hypocore, buzzer.wav) |
| snd/beep.mp3 | https://freesound.org/s/368779/ | 3, 2, 1 before the clock starts (gurie, Short beep countdown) |
| snd/flip.mp3 | https://freesound.org/s/84322/ | the word card turns over (Splashdust, flipCard.wav) |
| snd/right.mp3 | https://freesound.org/s/878603/ | a right guess (Qvantor, Correct Answer Ding) |
| snd/wrong.mp3 | https://freesound.org/s/692847/ | a wrong guess (Beetlemuse, False C) |
| snd/tada.mp3 | https://freesound.org/s/397353/ | a team or player wins (plasterbrain, Tada Fanfare G) |
| snd/pop.mp3 | https://freesound.org/s/253956/ | buttons, a new team, a doodle stroke starts (Mafon2, Bubble Pop) |
| snd/page.mp3 | https://freesound.org/s/397552/ | a new word card, the pad is cleared (LilMati, Page Turn 05) |
| snd/pencil.mp3 | https://freesound.org/s/761665/ | a doodle stroke being drawn (JellyDaisies, Pencil Scribble (9)) |
| snd/kids.mp3 | https://freesound.org/s/438421/ | children cheer for a right guess (craigsmith, G29-61-Children Cheering) |
| snd/cheer.mp3 | https://freesound.org/s/736924/ | a crowd cheers for the winner (Robo9418, 100 STUDENTS CHEERING) |
| snd/marker.mp3 | https://freesound.org/s/400914/ | the felt pen on the drawing pad, played while the pen moves (luke2578, Sharpie Marker Pen Writing and Scribbling on Paper) |
| snd/music-party.mp3 | https://freesound.org/s/383023/ | music on the menu and in Party mode ("short ukulele loop", reasanka) |
| snd/music-solo.mp3 | https://freesound.org/s/682461/ | music in Solo mode ("ukulele loop", muri_kuri) |

## Word-card pictures (words/words.json)

The 335 colour pictures on the Party word cards are Twemoji graphics, copyright Twitter, Inc. and other contributors,
licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/), from https://github.com/jdecked/twemoji (v17.0.3).
They are stored unchanged as SVG inside words.json (`tools/pics.py`). The word list itself (`tools/wordlist.py`) was written for this game.

## Solo doodles (doodles/doodles.json)

Drawings from the Quick, Draw! dataset by Google, licensed under CC BY 4.0
(https://github.com/googlecreativelab/quickdraw-dataset, simplified drawings). 111 categories, 20 drawings each, only drawings
the dataset marks as recognised, each one checked by hand (`tools/qd_pick.mjs`, `tools/qd_reject.txt`, `tools/qd_dropcats.txt`).
Stored as compact stroke data: each stroke is base64url bytes x,y,x,y in a 256 x 256 box. The raw dataset files are not kept in any repo.

## Font

fonts/title.woff2: Baloo 2 ExtraBold (Ek Type), SIL Open Font License 1.1 (fonts/OFL-Baloo2.txt), Latin subset by `tools/fonts.py`.

## Made in code for this game

The Doodlewump creature, the paper themes, the drawing pad, the confetti and the game itself.
