# A custom character from a picture

Works from a screenshot of a Roblox avatar, a drawing, or any picture of a character. The result is one settings file,
`characters/<name>.json`, and every reel can use it again.

Use the user's own avatar or drawing, or an original idea. If the picture shows someone else's known character, or a real person, say so
and offer an original one with the same mood.

## Steps
1. Save the picture as `characters/<name>.png`. Look at it. If you cannot open pictures, ask the user to describe it with the list below.
   **If it is a flat drawing or a photo of one, and you can generate pictures**, first make a helper picture: "the same character as a blocky
   toy avatar, standing straight, front view, whole body, plain grey background, soft studio light, no text". Show it to the user. When they like
   it, save it as `characters/<name>.png` and work from that one: blocks are far easier to copy than brush strokes.
2. Write down what you see, top to bottom: headwear, hair (length, fringe, colour, second colour), eyes (colour, shape, sleepy or wide),
   brows, skin, top (colour, pattern, sleeves), anything around the neck, bag or belt, hands, trousers, shoes. Then name the
   **one loud shape** people would recognise from a black shadow. That part has to be right.
3. Copy the nearest sample (`characters/milo.json` or `characters/nyx.json`) and change it. Take colours from the picture as hex codes.
4. Run `node make.mjs character <name>` and open `out/character-<name>.jpg`. The picture is on the left, your character on the right.
5. Name the three biggest differences, fix them, and run it again. Two or three rounds are normal. Then show the user.

Fix in this order: silhouette, hair, face, main colours, outfit, small details. Nobody sees a belt buckle if the hair is wrong.

**In a chat that cannot run programs** (for example Claude's free chat): do steps 2 and 3 and give the user one complete `<name>.json` file to save in
`characters/`. They render it and send the sheet back, then you do step 5.

## The settings
A whole character is one file like this one. Leave out what the character does not have.

    {
      "skin": "#f4cfb6",
      "hair": { "style": "spiky", "color": "#f3e9d8", "tip": "#ffd27a", "volume": 0.5 },
      "face": { "eyes": "#f0a020", "brows": "#b08a50", "eyeShape": "sleepy" },
      "top": { "color": "#ffb627", "pattern": "knit", "cuffs": "#a8580f", "hem": "#a8580f" },
      "scarf": "#3a4fa8",
      "bottom": { "color": "#3b4468" },
      "shoes": { "color": "#f4f4f8", "sole": "#c8ccdc" },
      "hat": { "style": "headphones", "color": "#2c3350", "trim": "#ffb627" },
      "extras": [ { "shape": "ring", "on": "head", "at": [-0.8, -0.25, 0], "size": [0.16, 0.16, 0.04], "turn": [0, 80, 0], "color": "#dfe6f5", "metal": 0.9 } ],
      "aura": "#ffc24a"
    }

| Setting | Values |
|---|---|
| `skin`, `hands`, `belt`, `straps`, `bag` | a colour. `hands` only for gloves. `straps` are two thigh straps with a pouch. `bag` hangs at the right hip with a strap across the body |
| `hair.style` | none, short, spiky, bowl, curtain, swept, slick (combed back in one piece), long, ponytail, twintails, buns, curly |
| `hair.fringe` | straight, short, spiky, split, side, up, none. Each style has its own if you leave it out |
| `hair.color`, `hair.tip`, `hair.tie` | main colour, second colour, hair band |
| `hair.length`, `hair.volume` | 0 to 1 |
| `face.eyes`, `face.brows`, `face.blush` | colours |
| `face.eyeShape` | round, sleepy, sharp, dots |
| `face.lashes`, `face.freckles` | true |
| `top` | `color`, `pattern` (knit, stripes, check, denim). `sleeves`, `cuffs`, `hem` and `jacket` are colours. `puffy`: true for big soft sleeves. `short`: true for a T-shirt or **rolled-up sleeves**, so the forearms are skin (`cuffs` then become the roll at the elbow). `logo` (one or two letters) and `logoColor` |
| `size` | 1 is a grown-up, 0.75 a child. From 0.5 to 1.4 |
| `scarf` | a colour, or `{ "color": "#...", "tail": false }`. `"point": true` makes it a kerchief with a point on the chest, `knot` is the colour of a small knot |
| `hood` | a colour: a hood lying on the shoulders |
| `bottom` | `color`, `pattern`, `short`: true |
| `shoes` | `color`, `sole`, `boots`: true, `fur` (a colour) |
| `hat.style` | none, cap, beanie, beret, newsboy (a soft cap with a small brim), headband, crown, headphones, horns, cat-ears, halo, with `color`, `trim`, and `pompom` for a beanie |
| `aura` | the colour of the glow and of the character's captions |

## Anything else: `extras`
Small shapes stuck to a body part. This is how wings, earrings, a sword, a badge or a tail are made:

    { "shape": "wing", "on": "head", "both": true, "at": [0.95, 0.72, -0.1], "size": [0.95, 0.85, 0.05], "turn": [0, -12, -20], "color": "#17191c" }

- `shape`: box, ball, stick, cone, ring, wing, sign (flat, shows `text`)
- `on`: head, body, left-hand, right-hand, left-arm, right-arm, left-leg, right-leg, ground
- `at`: right, up, forward from the middle of that part. `turn`: degrees. `both`: true adds the mirrored one
- `metal`: 0 to 1. `glow`: 1 or more makes it shine. `pattern`: knit, stripes, check, denim
- `name`: a name for a part that a reel can show or hide, like `"wheat"` or `"sword"`. Several shapes can share one name. `"hidden": true` if it starts out of sight.
  Build a thing twice, once in the mouth and once in the hand, and it can change hands in a cut
- Sizes to measure against: the head is 1.5 wide, 1.4 high and 1.4 deep, with its middle at 0, 0, 0. The body is 2 wide, 2 high and 1 deep, and
  its 0, 0, 0 is the bottom middle. A hand's 0, 0, 0 is its palm.
  With the arm hanging down, up is the second number. With `hand-out` (the left arm) the arm points forward and up is the
  third number, so a thing that is held out and has to stand up gets `turn` `[90, 0, 0]`

Glasses are two rings at `[0.33, -0.03, 0.78]` (`both`: true, size `[0.52, 0.52, 0.05]`) and a small box between them. A sword is a long thin box, a small wide box and a stick, all on `right-hand`. Build things from three to six shapes, not thirty.

## Making it better
| It looks | Change |
|---|---|
| Like a toy from a box, no character | One loud shape, bigger. Cut two small details |
| Muddy, everything one colour | One dark, one middle and one bright colour. Put the bright one near the face |
| Dead in the eyes | Strong eye colour, `sleepy` or `sharp` instead of `round`, brows darker than the hair |
| Flat hair | A `tip` colour, more `volume`, another `fringe` |
| Lost against the night | A lighter top or hair, and an `aura` colour the place does not have |
| Two heroes look alike | Different hair shape, different hat, and glow colours far apart |
