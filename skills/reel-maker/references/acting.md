# Characters who act

## Build
Blocky toy shapes, rounded edges, soft light and one loud shape (a hat, hair or a coat). Keep the character file separate so every
video can reuse it. Listeners need an expression too, not only the person talking.

## Faces are numbers
Draw each face from these controls. Starting values; adjust them to the character.

| Control | Relaxed | Cocky | Laugh | Cold | Rage | Fear | Shock | Regret |
|---|---|---|---|---|---|---|---|---|
| Eye open (left / right) | 0.86 | 0.66 / 0.72 | 0.62 | 0.52 | 0.92 | 1.32 | 1.28 | 1.12 |
| Lower lid raised | 0 | 0.28 | 0.75 | 0.10 | 0.35 | 0 | 0 | 0 |
| Pupil size | 1 | 1 | 0.85 | 0.85 | 0.62 | 0.34 | 0.50 | 1.10 |
| Inner brow height | 0 | -0.35 | 0.30 | -0.15 | -1 | 1 | 0.85 | 1 |
| Outer brow height | 0 | 0.25 | 0.60 | 0.15 | 0.55 | -0.35 | 0.75 | -0.60 |
| Mouth corners | 0.15 | 0.35 | 1 | -0.35 | -0.30 | -0.75 | -0.10 | -0.55 |
| One-sided smirk | 0 | 0.95 | 0 | 0 | 0 | 0 | 0 | 0 |
| Mouth open | 0 | 0 | 0.85 | 0 | 0.85 | 0.34 | 0.85 | 0.10 |
| Sweat | 0 | 0 | 0 | 0 | 0 | 1 | 0.35 | 0.50 |

Minus means lower. Eyes run from 0 (shut) to about 1.35, brows and corners from -1 to 1, the mouth from 0 to about 1.15. For a face
not listed, start from the nearest one: shy is Regret at one third strength. Speech adds mouth shapes on top of the expression.

## Movement
- Eyes move first, then brows, then the mouth.
- Keep both sides slightly different.
- Every movement needs a small wind-up and a settle.
- A calm hero moves only the lids, one brow and one corner of the mouth.
- If two expressions look alike side by side, push them apart before animating.
