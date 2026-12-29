---
name: bottle-pictures
description: Turn a photo of a bottle into the two pictures a water review needs, a still one and a turning one. Use when adding a water to the Sparkling Water Review post, or redoing a bottle picture.
---

Make two files in `content/posts/0010-sparkling-water-review/images/`:
`name.png`, the bottle, and `name-spin.webp`, the same bottle turning.
`layouts/shortcodes/bottle.html` says how to use them.

Ask for the height of the bottle in cm, cap included, and the full-size photo.

## The still

- 30 pixels per cm of real bottle, so bottles keep their real sizes next to
  each other. Never enlarge: if the photo has fewer pixels, ask for a better one.
- Upright, cropped to the bottle, width and height multiples of 8.
- Transparent around the bottle, with soft edges. No hand, no shadow.
- Clear glass shows the room behind it. Make the glass neutral grey and smooth
  the room away, but keep the reflections and the edges of the glass.
- Trace the outline by eye, on zoomed crops with a grid over them.
- Look at it on bright pink: leftover background doesn't show on white.

## The turning one

- Same size and position as the still, and starts from the same view, because
  it replaces the still when the popup opens.
- 7.2 seconds a turn, looping.
- Everything on the surface turns: label, cap ridges, marks in the glass, even
  fingerprints. Reflections of light stay where they are. With only the label
  turning it looks fake.
- Move less than a quarter of the gap between cap ridges per frame, or they
  flicker.
- If there is no photo of the back, repeat the front label there, and say that
  the back is made up.
- Animated WebP, not GIF: a transparent GIF has jagged edges.

## Before showing it

- Restart the Hugo server: it can keep serving a picture you replaced.
- These pictures are not in git. Copy the old ones before overwriting them.
