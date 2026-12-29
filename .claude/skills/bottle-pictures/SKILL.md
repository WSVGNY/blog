---
name: bottle-pictures
description: This skill turns a photo of a bottle into a still picture and a turning picture. Use it when the user gives you a photo of a bottle.
---

The user gives you only a photo. Do not ask for measurements. Make two files:

- `name.png` shows the bottle.
- `name-spin.webp` shows the same bottle turning.

## Still picture

- The bottle stands upright, even if it leans to a side or to the back in the
  photo.
- The background is transparent. Nothing else is in the picture.
- A big bottle looks bigger than a small bottle. A 750 ml bottle is about 800
  pixels tall.
- Do not enlarge the photo.
- Clear glass shows the room behind the bottle. Make that glass neutral grey.

## Turning picture

- Both pictures must have the same size, and the bottle must have the same
  position in both. The first frame must match the still picture.
- One turn has 72 frames and takes 7.2 seconds. The animation loops.
- The whole bottle turns, not only the label.
- Use an animated WebP. A transparent GIF has jagged edges.
