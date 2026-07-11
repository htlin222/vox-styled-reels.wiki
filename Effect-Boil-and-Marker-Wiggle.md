# Effect: Boil & Marker Wiggle

Two sibling effects give the typography its "drawn by hand, still wet" feel:

- **Boil** — every word jitters a sub-pixel amount, re-rolled ~10×/second, so
  static text looks alive (the classic animation term is "line boil").
- **Marker wiggle** — `**marked**` words get a red felt-tip underline drawn as a
  wobbly polyline that sags, overshoots, and jitters like a real stroke.

Both are built on the same two primitives from the
[Cookbook](Remotion-Effects-Cookbook): seeded `random()` and the low-fps boil
clock.

## Boil (`remotion/lib/boil.ts`)

The entire effect is 5 lines:

```ts
export function boilJitter(word, index, frame, theme) {
  const boilFrame = Math.floor((frame / theme.fps) * theme.boil.boilFps); // 30fps → 10Hz tick
  const x = (random(`boil-x-${word}-${index}-${boilFrame}`) - 0.5) * 2 * theme.boil.jitterPx;
  const y = (random(`boil-y-${word}-${index}-${boilFrame}`) - 0.5) * 2 * theme.boil.jitterPx;
  return { x, y };
}
```

How each piece earns its place:

- **`boilFrame`** — quantizes time to `boilFps` (default 10) ticks per second.
  The offsets only change when this integer changes, i.e. every 3 frames at
  30 fps. This is what separates "hand-drawn boil" from "camera shake".
- **Seed contents** — `word`, `index`, and `boilFrame`. Including `index` means
  two identical words in a line jitter independently; including `boilFrame`
  makes the jitter re-roll over time; including nothing else makes it fully
  deterministic across renders.
- **`(random(...) - 0.5) * 2 * jitterPx`** — maps `[0,1)` to `[-jitterPx, +jitterPx]`.
  Default `jitterPx: 1.4` — deliberately around one pixel. You should *feel* the
  boil, not *see* it.
- Separate seeds for x and y (`boil-x-…` / `boil-y-…`) so the motion isn't
  diagonal-locked.

Application (in `KaraokeText.tsx`): each word is an `inline-block` span moved
with `transform: translate(x, y)`. `transform` is used instead of
`margin`/`position` so the browser doesn't reflow the line — neighbors don't
shift, and sub-pixel values actually render (translate is not snapped to the
pixel grid).

```tsx
const j = boil ? boilJitter(w.word, i, frame, theme) : null;
<span style={{ display: "inline-block", transform: j ? `translate(${j.x}px, ${j.y}px)` : undefined }}>
```

**Tuning:** `boil.jitterPx` up to ~3 for a rougher zine look; `boil.boilFps`
down to 6 for a lazier wobble, up to 15 before it starts reading as vibration.

## Marker wiggle (`remotion/components/MarkerText.tsx`)

The red underline under `**marked**` words is an SVG polyline whose points are
recomputed per boil tick:

```ts
const boilFrame = Math.floor((frame / theme.fps) * theme.marker.boilFps);
const { segments, wobblePx, sagPx, overshootPct, strokeWidth } = theme.marker;

const points = Array.from({ length: segments + 1 }, (_, i) => {
  const t = i / segments;                                                   // 0 → 1 along the word
  const overshoot = i === 0 ? -overshootPct : i === segments ? overshootPct : 0;
  const wobble = (random(`marker-${text}-${boilFrame}-${i}`) - 0.5) * 2 * wobblePx;
  const bow = Math.sin(Math.PI * t) * sagPx;
  return { xPct: t * 100 + overshoot, y: height + bow + wobble };
});
```

Three deviations from a straight line are layered, each mimicking one physical
property of a real marker stroke:

| Term | Default | What it fakes |
| --- | --- | --- |
| `wobble` — seeded random per point, re-rolled per boil tick | ±2.4 px | an unsteady hand |
| `bow` — `sin(πt) · sagPx`, zero at ends, max mid-word | 3 px sag | ink/pressure sagging mid-stroke |
| `overshoot` — first/last x pushed past the word edges | ±3 % | the pen not stopping exactly at the letter |

The points are rendered as `segments` (default 9) individual `<line>` elements
with `strokeLinecap="round"` — round caps make the joints read as one continuous
felt-tip stroke rather than a polyline.

X coordinates are **percentages** (`x1="37.5%"`) while y is in px: the SVG is
absolutely positioned over the word at `width: 100%`, so the stroke stretches to
any word length with no measurement, while vertical wobble stays constant.

### The draw-on animation

The underline doesn't pop in — it sweeps left-to-right as the word is spoken,
via a `clip-path` on the SVG:

```tsx
const drawProgress = clamp01((currentMs - w.startMs) / theme.marker.drawMs); // 0→1 over 280ms
clipPath: `inset(-50% ${(1 - drawProgress) * 100}% -50% -50%)`
```

`inset(top right bottom left)`: only the **right** edge moves (from 100 % to
0 %), revealing the stroke like it's being drawn. The other three sides are
**-50 %** (i.e. expanded outward) so the clip never chops off the overshoot or
wobble that pokes outside the word's box. `drawProgress` is computed from the
word's TTS `startMs` (see [Karaoke Sync](Effect-Karaoke-Sync)), so the stroke
starts exactly when the narrator says the word.

### Where `marked` comes from

Card authors write `**word**` in the JSON text. `remotion/lib/markers.ts`
strips the markers before TTS (so they're *spoken* as plain text) and maps the
character ranges back onto the TTS word timings (`attachWordMarkers`), setting
`marked: true` on overlapping words. The mapping is by character offset with a
forward-only cursor, so repeated words resolve to the correct occurrence.

## Recipe: add a boiling element

1. Get `frame` (from props or `useCurrentFrame()`).
2. Compute a boil tick: `Math.floor((frame / theme.fps) * boilFps)`.
3. Seed `random()` with identity + tick; map to `[-amplitude, +amplitude]`.
4. Apply via `transform` (never layout properties).
5. Keep amplitude near 1–3 px and `boilFps` near 8–12.

Regression coverage lives in `remotion/lib/boil.test.ts` — it pins that the
jitter is stable within a tick, re-rolls across ticks, and stays in range. If
you add a new boiling element, test the same three properties.
