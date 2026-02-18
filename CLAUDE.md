# CLAUDE.md — Creative Code Experiments

## Project Overview

This is a collection of creative code experiments. They will eventually become interactive components on my portfolio website, but right now we're prototyping ideas in isolation.

## Project Structure

- Root folder: `experiments/`
- `experiments/index.html` — navigation page listing all experiments
- Each experiment lives in its own subfolder: `experiments/flock-of-cursors/`, `experiments/next-idea/`, etc.
- Each experiment subfolder contains its own `index.html` (and any additional CSS/JS files it needs)
- Navigation between experiments uses forward/back arrows and displays a small title for the current experiment. This navigation is consistent across all experiment pages.

## Experiment Page Layout

Every experiment page follows this layout:
- Page background is solid black
- Centered on the page is a 500px × 500px box with a thin white border (0.5px solid white)
- All interactive/visual content happens inside this box
- Forward/back navigation arrows and experiment title sit outside the box (above or below), styled minimally in white against the black background
- Desktop-only for now — no mobile or touch handling needed

## Typography

- Font: Roobert Regular, loaded via `@font-face` from `assets/fonts/Roobert-Regular.woff2` and `assets/fonts/Roobert-Regular.woff`
- Use `font-family: 'Roobert', sans-serif` on all pages

## Tech Stack

- HTML, CSS, and vanilla JavaScript as the baseline
- Libraries (p5.js, Three.js, etc.) via CDN are fine when they genuinely help, but prefer vanilla JS when the experiment is simple enough without one
- Everything must run in the browser with no build step — just static files I can open or host

## Creative Direction

- These experiments lean interactive and playful
- Prioritize things that feel alive, satisfying, and a little surprising
- Craft and polish matter — smooth easing, tasteful motion, small details that reward attention
- Code should be clean and commented so I can understand and tweak it later

## Workflow

When I describe a new experiment:
1. Set up its subfolder and files under `experiments/`
2. Build out the full working prototype
3. Update the `experiments/index.html` navigation to include it

When I start a new chat, I'll reference this file and describe the experiment idea. That's all the context you need.

---

## Experiment Ideas

### Flock of Cursors

A flock of cursor icons live inside the 500×500 box. They look like the default browser pointer cursor (the angled arrow shape). There are a few dozen of them (start with around 30-40).

**Idle state:** When the user's mouse is outside the box, the cursors sit still, scattered randomly across the box. They should feel like they've just landed — natural, casual placement, not a rigid grid.

**Active state:** When the user's mouse enters the box, the cursors come alive and begin flocking toward the user's cursor. They should move as a group using boid/flocking behavior — they loosely stay together, avoid overlapping each other, and generally drift toward the mouse position. The movement should feel organic and slightly lazy, not snappy or robotic.

**On mouse leave:** The cursors freeze in place wherever they are. When the mouse re-enters, they wake up and start flocking again.

**Personality variation:** Slight differences in speed, responsiveness, and how closely they follow. Some are eager and quick, some are sluggish and drift behind the group. Subtle size variation too (like 90%-110% scale). This should make the flock feel alive rather than mechanical.

**Visual details:**
- Cursor icons should be white (or very light) against whatever background works inside the box
- They should rotate to face the direction they're moving
- Smooth easing on all movement — nothing should feel abrupt
