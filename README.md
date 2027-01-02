<p align="center">
  <a href="https://github.com/Suraj64x/reel-maker/releases/latest"><img src="images/six-shots.webp" width="100%" alt="In this town, you never touch Smokie's marshmallow. Six shots play in order: he says it was his last one, holds a stick up to a black hole, winds it up, and eats it as cotton candy."></a>
</p>

<h1 align="center">reel-maker</h1>

<p align="center"><b>🎬 One sentence in. A 3D reel out.</b><br>A free skill for Google Antigravity and Claude Code that makes vertical, Roblox style 3D shorts in code.<br>No Blender, no editing app, no AI video generator.</p>

<p align="center">
  <a href="https://github.com/Suraj64x/reel-maker/releases/latest/download/reel-maker.zip"><img src="https://img.shields.io/badge/Download-reel--maker.zip-5b8cff?style=for-the-badge&labelColor=1b2340" alt="Download reel-maker.zip"></a>
  <img src="https://img.shields.io/badge/Price-Free-7c6cf2?style=for-the-badge&labelColor=1b2340" alt="Free">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-7c6cf2?style=for-the-badge&labelColor=1b2340" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://antigravity.google"><img src="https://img.shields.io/badge/Google%20Antigravity-1b2340?style=for-the-badge&logo=google&logoColor=white" alt="Google Antigravity"></a>
  <a href="https://claude.com/product/claude-code"><img src="https://img.shields.io/badge/Claude%20Code-1b2340?style=for-the-badge&logo=claude&logoColor=D97757" alt="Claude Code"></a>
  <a href="https://threejs.org"><img src="https://img.shields.io/badge/three.js-1b2340?style=for-the-badge&logo=threedotjs&logoColor=white" alt="three.js"></a>
  <a href="https://nodejs.org"><img src="https://img.shields.io/badge/Node.js-1b2340?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"></a>
  <a href="https://ffmpeg.org"><img src="https://img.shields.io/badge/FFmpeg-1b2340?style=for-the-badge&logo=ffmpeg&logoColor=white" alt="FFmpeg"></a>
  <a href="https://www.python.org"><img src="https://img.shields.io/badge/Python-1b2340?style=for-the-badge&logo=python&logoColor=white" alt="Python"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/YouTube%20Shorts-26345c?style=for-the-badge&logo=youtubeshorts&logoColor=white" alt="Made for YouTube Shorts">
  <img src="https://img.shields.io/badge/Instagram%20Reels-26345c?style=for-the-badge&logo=instagram&logoColor=white" alt="Made for Instagram Reels">
  <img src="https://img.shields.io/badge/TikTok-26345c?style=for-the-badge&logo=tiktok&logoColor=white" alt="Made for TikTok">
</p>

## 🚀 Get started

1. 📥 Download [`reel-maker.zip`](https://github.com/Suraj64x/reel-maker/releases/latest/download/reel-maker.zip) and leave it zipped.
2. 📋 Paste one of these into your app:

   **Google Antigravity** (works on the free plan)

   ```text
   Unzip reel-maker.zip from my Downloads folder into my personal skills folder, ~/.gemini/config/skills
   ```

   **Claude Code**

   ```text
   Unzip reel-maker.zip from my Downloads folder into my personal skills folder, ~/.claude/skills
   ```

3. ⌨️ Open a new chat and type your idea:

   ```text
   /reel-maker A quiet student breaks the school's power meter.
   ```

<details>
<summary>Install it as a Claude Code plugin instead</summary>

<br>

Run these two lines in Claude Code:

```text
/plugin marketplace add Suraj64x/reel-maker
/plugin install reel-maker@reel-maker
```

Then open a new chat and type `/reel-maker:reel-maker` followed by your idea.

</details>

## 🆓 Which app?

| | Google Antigravity | Claude, free chat | Claude Code |
|---|---|---|---|
| Price | Free plan, weekly limit | Free plan, usage limit | Paid plan |
| Turns your picture into a hero | ✅ | ✅ | ✅ |
| Writes the script and the shots | ✅ | ✅ | ✅ |
| Renders the video for you | ✅ | You run one command | ✅ |

You can mix them: let Claude's free chat write the hero and the script, and let Antigravity render.

<details>
<summary>How to use it in Claude's free chat</summary>

<br>

1. Unzip `reel-maker.zip` and copy its `starter` folder somewhere as `my-reel`.
2. In [claude.ai](https://claude.ai), attach `references/character.md` and your picture (or paste the file's text, if it won't take `.md` files), and send:

   ```text
   Read character.md. Make the character in this picture. Tell me the one loud shape
   first, then give me one file called hero.json.
   ```

3. Save the file in `my-reel/characters`, open a terminal in `my-reel` and run `node make.mjs character hero`.
4. Send back the picture from `out/character-hero.jpg` and ask:

   ```text
   Left is my picture, right is your version. Name the three biggest differences,
   fix them, and give me the whole file again.
   ```

5. For the video, attach `references/script.md`, `references/shots.md` and `references/starter.md` and ask for the script first, then for one file called `reel.json`. Run `node make.mjs check`, paste back anything it complains about, then run `node make.mjs draft`.

</details>

## 🧍 Your picture becomes the hero

Give it a screenshot of your Roblox avatar, a drawing or any character of your own. It writes one settings file, renders your hero from every side and compares it with your picture.

<img src="images/drawing-to-hero.jpg" width="100%" alt="A sketch of a kid with curly orange hair, round glasses and a giant spoon, next to the same character as a blocky 3D hero">

A flat drawing works best in two steps: first a blocky picture of it, then the 3D hero. The first prompt below does both.

<img src="images/characters.jpg" width="100%" alt="Two sample heroes, Milo and Nyx, each shown from the front, side and back, with eight faces and a glow">

Milo and Nyx come with the skill. Your hero works in every reel after that.

## 💬 Prompts to copy

Start each one in a new chat in the same folder.

**1. Make the hero.** Put your picture in the folder first and call it `hero.png`. If it already is a Roblox avatar, leave out the first sentence.

```text
Make a picture of the character in hero.png as a blocky toy avatar: standing straight,
front view, whole body, plain grey background, no text. Save it as hero-blocky.png.
Then use the reel-maker skill and make that into a 3D character called hero.
Work in a new folder called my-reel. Render the character sheet, look at it next to the
picture, and fix the three biggest differences. Do that twice, then show me the sheet.
```

**2. Make the reel.**

```text
Use the reel-maker skill in my-reel. Make a 20 second reel with my hero and a rival you
invent: a staring contest in the town at night that gets way too serious, with a funny
last line. Show me the script first.
```

**3. Get real voices, free.**

```text
List the lines of each character, each on its own line with <long pause> between them,
and one sentence on how that character speaks. I will make the voices in Google AI Studio.
```

Paste each list into [Google AI Studio](https://aistudio.google.com/generate-speech), pick a voice, download the file into `my-reel`, then:

```text
Cut milo.wav and nyx.wav into their lines with make.mjs voices, fit the times to them,
build the whole reel, and make the draft video.
```

**4. Make it better.**

```text
Look at every picture on the contact sheet. Name the five weakest moments and say why.
Fix them one at a time, and show me the same moment before and after.
```

**5. Let it watch its own video.** Gemini in Antigravity can open videos, with sound.

```text
Watch out/draft.mp4 from start to end like a bored stranger. Tell me the second you would
scroll away, every line you cannot hear, and every effect that is too loud. Fix those.
```

**6. Make a hit land.**

```text
The hit at second 12 feels weak. Make the silence before it longer, the touch smaller,
and the person who gets hit fly further. Then show me every moment around it.
```

**7. Clean captions.**

```text
Show two to four words at a time in the bottom third, never over a mouth. White letters
with a dark outline. One word per line is twice as big and in the speaker's colour. Each
word pops in as it is said.
```

## 🎬 What it does

It works through these in order, and stops for your OK at every ✋.

| Step | You get |
|---|---|
| 📝 **Script** ✋ | Every second, speaker, line and shot in one table |
| 😐 **Character and place** ✋ | A hero you can reuse, with a face made of numbers |
| 🎙️ **Voices** | Every line as its own file, and mouths that move with it |
| 🎞️ **Rough pass** ✋ | The whole reel at low quality, on one sheet |
| ✨ **Finish** | The weak shots fixed, then titles, sound and music |
| ✅ **Checks** | Length, loudness, words and titles, on the finished file |
| 📮 **Posting text** | A cover frame, titles, captions and hashtags |

You can also ask for one part only, like a script or a better title.

## 🔍 It looks before you do

This is a whole reel on one sheet. Your AI checks a sheet like this, names the five weakest moments and shows you the list before the final render.

<img src="images/contact-sheet.jpg" width="100%" alt="A hundred small frames from the marshmallow reel on a single sheet, in order">

## 📂 What's inside

```text
skills/reel-maker/
├── SKILL.md            the steps, the rules and the final checks
├── references/
│   ├── script.md       five parts of a strong idea, plans for 20, 30 and 45 seconds
│   ├── character.md    from your picture to a 3D character
│   ├── starter.md      every move, face, camera and effect you can use
│   ├── acting.md       eight expressions as numbers
│   ├── shots.md        camera angles, and a big moment in six shots
│   └── posting.md      titles, app limits and reading the retention graph
└── starter/            a small 3D studio, so the AI doesn't start from zero
    ├── reel.json       the sample reel: change this to make yours
    ├── characters/     one settings file per hero
    └── make.mjs        checks, pictures, draft and final video
```

It's all plain text and code, so you can read it and change anything. To see the sample reel right away, run this in the `starter` folder:

```text
node make.mjs draft
```

## 🧰 What you need

- **Google Antigravity**, which has a [free plan](https://antigravity.google/docs/plans) with a weekly limit, or **Claude Code**, which comes with Claude's [paid plans](https://claude.com/pricing)
- **Node.js, Google Chrome and FFmpeg**
- **Voices**: your own recordings, [Google AI Studio](https://aistudio.google.com/generate-speech) with a free Google account, or Kokoro, which runs on your computer with Python

It checks what's missing and asks before it installs anything.

## 📝 Good to know

- 📈 Nobody can promise you views, and this skill doesn't either.
- 🧠 Free models need more rounds than paid ones. Use the "make it better" prompt two or three times.
- 🐢 The final video takes a few minutes, and much longer without a graphics card.
- 🦸 Make your own hero. The skill won't copy another creator's characters, scripts or music.

## 🎮 More free skills

[story-maker](https://github.com/Suraj64x/story-maker) makes "what if" cartoons with a narrator, 16 detailed places and your own hero, as a Short or a long video.

## 📄 License

[MIT](LICENSE) © 2026 SMOWKiE. Use the skill, change it and share it, for free or for paid work. The reels you make with it are yours.

Milo and Nyx, the two sample heroes, are free to use too. Smokie and Noodle, who are shown in the other pictures, aren't part of the license.

The starter includes [three.js](https://threejs.org) (MIT) and the font [Lilita One](https://fonts.google.com/specimen/Lilita+One) (SIL Open Font License).

<sub>Not made or endorsed by Google, Anthropic or Roblox.</sub>
