---
name: reel-maker
description: Makes a vertical 9:16 animated reel of 50 seconds or less, fully in code, from one rough idea - script, 3D character, shots, voices, titles, sound, checks and posting text for Instagram Reels, YouTube Shorts and TikTok. Also turns a picture, such as a Roblox avatar or a drawing, into a custom blocky 3D character. Use when someone wants to make, plan, script, fix, title or post a short 3D or anime-style character video, a reel, a Short or a TikTok, wants a 3D character from a picture, or asks why people stop watching a reel.
---

# Reel maker

Turn one rough idea into a finished vertical video. The picture is drawn in code (three.js in headless Chrome), the sound is mixed
in code, and FFmpeg joins them. No AI video generator is needed.

**Start from `starter/`.** It is a small working studio with characters, faces, moves, places, cameras, effects, captions and sound. Read
`references/starter.md`, copy the folder into the user's project and fill in its files. Write your own engine only if the user asks for a look it cannot give.

Work through the steps in order. **Stop for the user's OK after steps 1, 2 and 4.** If they only ask for one part (a script, a
character, titles, a fix), do only that part.

## Rules that never change
- 1080 x 1920, 30 frames a second, 50 seconds or less. Aim for 40 to 45. One exception: if the user wants TikTok Creator Rewards, tell
  them it needs over one minute and offer a longer version.
- The first frame is already action. No logo, greeting or empty place.
- Never copy another creator's script, character, shots or music. If the user shares a video they like, keep only the general idea
  (a reveal, an underdog, a contest) and write new events, names, lines and pictures. Say what you changed.
- Look before you show: check a contact sheet of the whole reel, then every frame of the fast moments (hits, flashes, blinks).
- Never promise views, followers or money.
- Ask before installing anything, before spending the user's credits and before posting anywhere.

## 0. Check the computer (before the first render, not needed for a script)
Run `node make.mjs check` in the copied starter. It looks for Node.js, Google Chrome and FFmpeg. Python is only needed for the free voices. List what is missing and its official source, and ask before installing.

## 1. Script
Read `references/script.md`. Give the table and the three sentences it asks for. If the idea lacks one of the five parts, write in a
suggestion and mark it as yours. Wait for the OK.

## 2. Character and place
Read `references/character.md`, and `references/acting.md` for the faces. With a picture from the user, build the character from it. Without one, invent a hero with one loud shape
that reads at thumbnail size. Give the other speakers different hair, hats and glow colours. Render each character's sheet, look at it, fix the three biggest
differences, and only then show it, together with one still of the place. Wait for the OK.

## 3. Voices and timing
Make the voices before the final timing. Good voices matter more than good pictures: read "Voices" in `references/starter.md` and offer the user their own recording, Google AI Studio (free) or
`voice.py` (free, on their computer, flatter). Write out the lines per character with one sentence on how they speak, ready to paste. Give each character one voice. Then move the `at` times so lines
do not overlap, and leave about half a second of silence before the biggest moment. If you can open audio files, listen to every line and say which one sounds wrong. If not, ask the user to listen once.

## 4. Rough pass
Read `references/shots.md`. Write the shots and effects in `reel.json`, run `check`, then `sheet`, and look at every picture on it. Look again at each
moment around the hits with `sheet <from> <to>`. Name the five weakest moments yourself and fix them. Then make the `draft` video. If you can open video files (Gemini can), watch it from start to end like a bored stranger, and write down the second you would scroll away, every line you cannot hear and every
effect that is too loud. Fix those, show the draft with your list, and wait for the OK.

## 5. Finish
Fix the weak moments one at a time. For each fix, say the cause in one sentence, change only that shot and show the same frames
again. Then add titles and sound:
- Captions: the starter shows two to four words at a time, with one big word per line in the speaker's colour. Pick the `big` word that carries the joke or the threat. Change their look in `src/titles.js`. Keep them between 12% and 80%
  of the height, off the mouths and out of the right-hand 15%, where the apps put buttons.
- Sound: keep only effects that tell the story, one per moment. Voices first, music second, effects last. Go silent just before the biggest moment.
- Music: the built-in beat is made in code. Or use a track the user has the right to use. Never take it from another video.
- Run one render at a time. Two at once can freeze a weak computer.

## 6. Check the finished file, not the draft

    node make.mjs final
    ffmpeg -hide_banner -i out/final.mp4 -af ebur128 -f null -

Pass only if all of these are true: 50 seconds or less; between -15.5 and -13 LUFS; every line is heard and its caption matches; no title covers a mouth; no hat
or word is cut off; nobody blinks on a key line; the last frame leads into the first; the story is clear without sound.
Tell the user what you caught and fixed.

## 7. Posting text
Read `references/posting.md`. Give a cover frame, three titles, one caption per app and the hashtags. Post only if the user asks.
