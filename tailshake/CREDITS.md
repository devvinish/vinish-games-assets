# TAILSHAKE credits

Everything in TAILSHAKE is either public domain (Creative Commons Zero) or made by the game itself. No car carries a real brand or logo.

## 3D models: Kenney (CC0)

All models are from Kenney's free kits at https://kenney.nl, released under Creative Commons Zero. They are packed and compressed by `tools/kenney.mjs`.

| File | Kits | What is in it |
|---|---|---|
| `models/ts-city.glb` | City Kit (Roads), City Kit (Commercial), City Kit (Suburban), City Kit (Industrial) | road tiles, street lights, traffic lights, shops, towers, houses, factories, trees, yard props |
| `models/ts-cars.glb` | Car Kit | the ten garage cars, the police car, traffic cars and trucks, car debris, the cone and the crate |

## Sounds

`tools/sndpack.py` cuts and packs them into `snd/ts-sfx.mp3` (one sprite of every effect), `snd/ts-music.mp3` and `snd/ts-chase-music.mp3`.

### Freesound (all Creative Commons 0)

| Use in the game | Sound | Author | Link |
|---|---|---|---|
| crash, tyre screech into a crash | Car Accident with Squeal and Crash | HoBoTrails | https://freesound.org/s/426021/ |
| hit | Collision | qubodup | https://freesound.org/s/332058/ |
| light hit | Fast Collision | qubodup | https://freesound.org/s/332056/ |
| horn | JM_TRANSPORT_EXT_Horn 01a - Car_Short_Mini Countryman.wav | Julien_Matthey | https://freesound.org/s/436589/ |
| police siren (wail) | Police_Siren_Final.wav | TheDoctorGoat | https://freesound.org/s/240207/ |
| police siren (hi-lo) | Two-Tone Siren Hi-Lo | Qvantor | https://freesound.org/s/882917/ |
| tyre squeal in corners | screeching tyres / tires | johnnydekk | https://freesound.org/s/614627/ |
| menu music | Southside Funk.wav | BaDoink | https://freesound.org/s/553380/ |
| chase music | Disco funk loops 001 remix 1 long loop 120 bpm.wav | josefpres | https://freesound.org/s/572781/ |

### Kenney (CC0)

Impact Sounds (metal, plate, glass, plank, tin, bell and punch hits, the cone) and Interface Sounds (click, pickup, nitro, radio, busted, win, cash), from https://kenney.nl.

### Made by the game

The engine sound is made in the browser by `src/js/08-audio.js` (two oscillators and a filter). It uses no sample.

## Code

three.js r170 (MIT), loaded from jsDelivr.
