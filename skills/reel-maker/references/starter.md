# The starter: a reel without writing an engine

`starter/` is a small working studio: characters, faces, moves, places, cameras, effects, captions and sound. You fill in two kinds of
files: `characters/<name>.json` and `reel.json`. Do not rewrite the engine in `src/`. For something it cannot do, use `custom.js`.

## Begin
Copy the whole `starter` folder to a new folder in the user's project, for example `my-reel/`, and work there. Then:

    node make.mjs check               is everything installed, and is reel.json correct?
    node make.mjs character milo      one character from all sides, with every face
    node make.mjs sheet               the whole reel on one picture, two frames a second
    node make.mjs sheet 11 12.5       every moment of one short part
    node make.mjs still 2.5,7         full-size pictures
    python voice.py                   free voices (needs: pip install kokoro-onnx soundfile)
    node make.mjs voices milo a.wav   cuts one long recording into milo's lines
    node make.mjs draft               a quick small video with sound
    node make.mjs final               1080 x 1920, 30 frames a second

It needs Node.js, Google Chrome and FFmpeg. There is no `npm install`. Results land in `out/`. `check` explains every mistake it finds, so run it after every change.

## reel.json
Copy the sample and change it. Times are seconds from the start.

- `place`: town, school, rooftop, studio. `time`: night, sunset, day
- `cast`: who plays. The name is the file in `characters/`. `voice` and `speed` are for `voice.py`
- `lines`: `who`, `at`, `say` (nine words at most), `big` (the one word of the line shown large). Count on about a third of a second per word until the voices exist
- `shots`: one after another with no gaps. `from`, `to`, `view`, `on` (who we look at), `move`, `people`
- `fx`: `at`, `what`, `on` (a name or `[x, z]`), `color`, `size` (1 is normal), `length` in seconds, `volume` (1 is normal)
- `quiet`: `[[from, to]]`, the music stops there and effects do not ring into it. `beat`: speed of the built-in beat, 0 for none. Or save your own as `audio/music.mp3`;
  `musicFrom` is the second of the song where the reel starts
- `musicVolume`, `fxVolume`: 1 is normal. Voices always come first: music and effects get quieter while somebody talks

**People stay as they were.** Write only what changes in this shot. Everybody starts out of sight until a shot names them; `"gone": true` removes them again.

| In `people` | Meaning |
|---|---|
| `at`, `to` | place as `[x, z]`; with `to` they move there during the shot. Two people talking stand at about -2.4 and 2.4 |
| `face` | another name, camera, left, right, away, or degrees |
| `act` | stand, pockets, arms-crossed, walk, cool-walk, run, point, finger-up, raise-hand, hand-out, guard, punch, kick, dodge, hit, fall, float, kneel, laugh, shrug, look-up, look-down, turn-head, sneeze, sit, lie, stomp, wave |
| `mood` | relaxed, bored, cocky, laugh, cold, rage, fear, shock, regret, closed |
| `aura` | 0 to 1.5. `[0.5, 1.4]` grows during the shot |
| `y`, `toY` | height above the ground |
| `props` | shows or hides a named part of the character: `{ "wheat": false, "sword": true }` |

A crowd is two to four more people in `cast`, standing at about `[-5, -6]` to `[5, -6]`, behind the two who talk.

`act` and `mood` can change inside a shot: `"act": [[0, "stand"], [0.7, "hit"]]`, in seconds from the start of the shot.

| `view` | Use it for |
|---|---|
| face, eyes | a reaction. `eyes` is almost too close |
| medium | talking |
| low | someone who feels powerful |
| two | both people, from the side |
| over | past one person's shoulder at the other |
| wide, far, top | the place, being alone, the result |
| side, back, feet | arriving, leaving, a secret |
| prop | a close-up of one named thing: `"view": "prop", "on": "milo", "prop": "sword"`. For the clue, and for anything that changes hands |

`move`: push, pull, crash, orbit, rise, drop, tilt-up, still. Extra: `angle` (degrees around the person), `zoom`, `roll`, `noBlink`, `together` (do not hide the other person),
`light` (1 is normal, 0.35 is a dark sky; `[1, 0.4]` gets dark during the shot, and it stays until you change it). Glow looks strongest when the place is dark.

`fx`: flash, ring, dust, sparks, cracks, debris, stones (they rise and float; set `length`), pillar (light shooting up around a person), lightning, speed, shake, and sound only: whoosh, rise, ding, boom. Each has its own sound, all about equally loud and below the voices; `"sound": null` keeps it quiet. A `rise` that starts 1.2 seconds before a big moment leads into it.

## Voices
The voice decides if people stay. From best to quickest:
1. **Your own voice** or a friend's, recorded on a phone.
2. **Google AI Studio**, free with a Google account: aistudio.google.com, Generate speech. Write the lines of one character, each on its own line with
   `<long pause>` between them, say how they speak in the style box ("sleepy, polite, almost bored, close to the microphone"), and download the WAV. Only spoken words belong in the text,
   because everything in it is read out loud; the style box is for directions.
   Then `node make.mjs voices milo milo.wav` cuts it into the right files. One recording per character keeps the voice the same in every line.
3. `python voice.py`, free and offline, but flatter.

Give every character one clear manner of speaking and a different pitch. Calm characters speak quietly and close, they never shout.

## Music
Find the second where the beat drops (listen, or ask the user) and put the strongest entrance exactly there, with `musicFrom` if needed. Cuts on the beat feel
right: one beat lasts 60 / beats per minute. Silence right before the biggest or funniest moment is the loudest effect there is. Use one big sound
per moment, not three: set `"sound": null` on the others. Only use music you are allowed to publish.

## A hit that lands
Contact at second T. Shot `two` from about T - 0.7. The attacker gets `punch`, `point` or `stomp` shortly before T, the other one `hit` or `dodge` at T. Then `speed` at T - 0.1, and `ring`, `sparks` and `debris` at T, all on the one who is hit. Cut to a face half a second later.

## Something the starter does not have
Write it in `custom.js` with three.js: a marshmallow, a moon that cracks, a car. `build()` adds it to `scene` once, `frame(t, ...)` moves it. Use only `t`, never a counter or a random number, so every frame can be made again. Read
`src/fx.js` for short examples.

## Before you show it
Open `out/sheet.jpg` and look at every picture. Ask of each one: who is this about, can I see the face, do two neighbours look the same? Name the
five weakest and fix those first. Then look at every moment around the hits with `sheet <from> <to>`.
