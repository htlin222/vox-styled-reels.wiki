# Remotion Effects Cookbook

This page (and its children) explains **how every visual effect in the videos is
actually built**, at the level of detail another agent needs to reproduce or
extend them. [Content Production Design](Content-Production-Design) covers the
*why* (design intent); these pages cover the *how* (mechanics, code, gotchas).

## The pages

| Effect | Page | Source of truth |
| --- | --- | --- |
| Hand-drawn "boil" text jitter + wobbly marker underline | [Boil & Marker Wiggle](Effect-Boil-and-Marker-Wiggle) | `remotion/lib/boil.ts`, `remotion/components/MarkerText.tsx` |
| Word-level karaoke highlight synced to TTS | [Karaoke Sync](Effect-Karaoke-Sync) | `remotion/lib/karaoke.ts`, `remotion/lib/scanHoldIndex.ts`, `remotion/components/KaraokeText.tsx` |
| Autofocus zoom intro/outro, whole-video push-in, title settle | [Camera Zoom & Push-In](Effect-Camera-Zoom-and-Push-In) | `remotion/lib/opening.ts`, `remotion/compositions/LongForm.tsx` |
| Grain, paper, grid, vignette, misregistration shadow, scramble, theme system | [Texture & Style System](Effect-Texture-and-Style-System) | `remotion/theme.defaults.ts`, `remotion/components/*.tsx` |

## Three foundations every effect shares

Understand these first — every recipe below assumes them.

### 1. Everything is a pure function of the frame number

Remotion renders each frame independently (possibly in parallel, possibly
out of order). There is **no state between frames**: no `useState` animations,
no `setInterval`, no springs carried across renders. Every effect is written as

```
visual property = f(frame, constants)
```

`useCurrentFrame()` gives the frame; `interpolate(frame, [a, b], [from, to])`
maps it to a value. If you can't express an animation this way, restructure it
until you can.

### 2. Deterministic randomness: `random(seed)`, never `Math.random()`

`Math.random()` would give a different value on every render pass — frames
rendered on different workers would disagree, and re-renders wouldn't be
reproducible. Instead, Remotion's `random(seed: string)` hashes the seed string
to a stable number in `[0, 1)`. The **seed encodes everything the value should
depend on**:

```ts
random(`boil-x-${word}-${index}-${boilFrame}`)  // varies per word, per position, per boil tick
random(`grid-dot-${i}-${j}`)                     // fixed per grid cell, same on every frame
```

Want a value that changes over time? Put a time-derived integer in the seed.
Want it static? Leave time out. That's the whole trick.

### 3. The "boil clock": low-fps re-rolling

Hand-drawn animation wobbles at ~8–12 fps even when the film runs at 24/30 —
that's what makes it read as "drawn". Every organic effect here quantizes the
30 fps frame counter down to a slower tick and uses **that** in the random seed:

```ts
const boilFrame = Math.floor((frame / theme.fps) * theme.boil.boilFps); // 30fps → 10Hz
```

The random offset then only re-rolls when `boilFrame` increments (every 3
frames at the defaults). Re-rolling at full 30 fps looks like electronic noise;
at 10 fps it looks like a human redrawing the line. `boilFps` is the single most
important knob for the hand-made feel.

## The tuning loop

All effect strengths live in [`remotion/theme.defaults.ts`](https://github.com/htlin222/vox-styled-reels/blob/main/remotion/theme.defaults.ts)
and are overridable from `config.toml` (then `pnpm sync-config`). To iterate:

```bash
pnpm studio                                    # live preview, scrub the timeline
pnpm still LongForm <cardId> <frame> out.png   # single-frame check of a real render
```

Layout/asset bugs (overflow, 404'd audio) only show up in real renders, not in
vitest — always eyeball a few stills after touching an effect.
