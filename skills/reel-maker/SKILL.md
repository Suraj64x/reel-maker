---
name: reel-maker
description: Makes a vertical 9:16 animated reel of 50 seconds or less, fully in code, from one rough idea - script, 3D character, shots, voices, titles, sound, checks and posting text for Instagram Reels, YouTube Shorts and TikTok. Use when someone wants to make, plan, script, fix, title or post a short 3D or anime-style character video, a reel, a Short or a TikTok, or asks why people stop watching one.
---

# Reel maker

Turn one rough idea into a finished vertical video. The picture is drawn in code (three.js in headless Chrome), the sound is mixed
in code, and FFmpeg joins them. No AI video generator is needed.

Work through the steps in order. **Stop for the user's OK after steps 1, 2 and 4.** If they only ask for one part (a script, titles,
a fix), do only that part.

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
Check Node.js, Google Chrome, FFmpeg and Python, plus faster-whisper (word times) and Kokoro (a free local voice) if they will be used. List what is missing and its official source, and ask before installing. Then render
a 2-second test: a turning cube, 1080 x 1920, 30 fps. If the computer has no graphics card, say that rendering will be slow and
draft at half size.

## 1. Script
Read `references/script.md`. Give the table and the three sentences it asks for. If the idea lacks one of the five parts, write in a
suggestion and mark it as yours. Wait for the OK.

## 2. Character and place
Read `references/acting.md`. Build one reusable hero with one loud shape that reads at thumbnail size, make the other speakers from the
same body with different hair, clothes and colours, and build one simple bright
place with one object the story depends on. Show front, side and back, the main expressions side by side, and three empty 9:16 views
of the place. Wait for the OK.

## 3. Voices and timing
Record or generate the voices before animating. Give each character one voice and one direction, for example
`[calm, bored, completely unbothered]`. Transcribe the recordings with faster-whisper to get the time of every word and save it all in `script.json`:
speaker, audio file, start, end and word times. Mouths, shots and titles read their times from that one file. With no voices yet, use
Kokoro as a stand-in and say so. You cannot hear: compare the transcript with the script word by word, and ask the user to listen once.

## 4. Rough pass
Read `references/shots.md`. Animate the whole reel at low quality. Make a contact sheet and look at every picture on it:

    ffmpeg -y -i draft.mp4 -vf "fps=2,scale=180:-1,tile=10x10" -frames:v 1 sheet.jpg

A sheet shows only two frames a second, so also export every frame around each hit and each key line. Name the five weakest moments yourself, then show the sheet and the list. Wait for the OK.

## 5. Finish
Fix the weak moments one at a time. For each fix, say the cause in one sentence, change only that shot and show the same frames
again. Then add titles and sound:
- Titles: only the two or three words that matter, one colour per character, never over a mouth. Keep them between 12% and 80%
  of the height and out of the right-hand 15%, where the apps put buttons. Check each title as a still over its real frame.
- Sound: keep only effects that tell the story. Lower the music under every line. Go silent just before the biggest moment.
- Music: make it in code, or use a track the user has the right to use. Never take it from another video.
- Run one render at a time. Two at once can freeze a weak computer.

## 6. Check the finished file, not the draft

    ffmpeg -hide_banner -i reel.mp4 -af ebur128 -f null -

Pass only if all of these are true: 50 seconds or less; between -15 and -13 LUFS; the transcript of the
finished file matches the script; no title covers a mouth; no hat,
score or word is cut off; nobody blinks on a key line; the last frame leads into the first; the story is clear without sound.
Tell the user what you caught and fixed. To correct the loudness:

    ffmpeg -y -i reel.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=11 -ar 48000 -c:v copy -c:a aac -b:a 192k reel-final.mp4

## 7. Posting text
Read `references/posting.md`. Give a cover frame, three titles, one caption per app and the hashtags. Post only if the user asks.
