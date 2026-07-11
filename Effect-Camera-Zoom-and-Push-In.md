# Effect: Camera Zoom & Push-In

Nothing in the frame ever sits perfectly still, yet there is no "camera" —
just three scale/blur treatments applied to the whole view, plus a title that
zooms itself into place. All of it is `interpolate()` over the frame counter
(see [Cookbook foundations](Remotion-Effects-Cookbook)).

## The layer where it happens

In both compositions, everything renders inside one transformed `AbsoluteFill`:

```tsx
const open = openingEffect(frame, theme);
const close = closingEffect(frame, totalFrames, theme);
const drift = interpolate(frame, [0, totalFrames], [1, theme.camera.pushInScale]);
const viewScale = open.scale * close.scale * drift;   // effects compose by multiplication
const viewBlur = open.blurPx + close.blurPx;          // blurs compose by addition

<AbsoluteFill style={{ transform: `scale(${viewScale})`, filter: viewBlur ? `blur(${viewBlur}px)` : undefined }}>
```

Multiplying scales / adding blurs means each effect can be written in isolation
and they combine without coordination — the opening only deviates from 1/0 in
its first frames, the closing only in its last.

## 1. Opening "autofocus" zoom (`remotion/lib/opening.ts`)

Zoom from `startScale` (1.05) down to 1 over `settleFrames` (12), while the
blur *hunts* like a camera autofocus instead of fading linearly:

```ts
const scale = interpolate(frame, [0, settleFrames], [startScale, 1], { easing: easeOutCubic, ... });
const blurPx = interpolate(
  frame,
  [0, settleFrames * 0.25, settleFrames * 0.5, settleFrames * 0.75, settleFrames],
  [maxBlur, maxBlur * 0.2, maxBlur * 0.55, maxBlur * 0.1, 0],
);
```

The blur keyframes are the whole trick: **12 → 2.4 → 6.6 → 1.2 → 0 px**. It
nearly locks focus, overshoots back out, then settles — the signature wobble of
an AF motor. A monotonic blur-out reads as a bland fade; the non-monotonic
sequence reads as a *lens*. `easeOutCubic` on the scale makes the zoom land
softly rather than stopping abruptly.

## 2. Closing mirror

`closingEffect` is the same shape reversed, mapped onto the last
`endFadeFrames` (30) of the video: scale eases 1 → 1.05 with `easeInCubic`
(starts imperceptibly, accelerates away) and blur hunts upward
(0 → 1.2 → 6.6 → 2.4 → 12). Intro and outro bookend each other — the video
"racks into focus" at the start and "loses focus" at the end.

## 3. Imperceptible whole-video push-in

```ts
const drift = interpolate(frame, [0, totalFrames], [1, theme.camera.pushInScale]); // 1 → 1.015
```

A 1.5 % zoom spread across the *entire* duration — roughly 0.03 %/second. No
easing, no keyframes. Below the threshold of conscious notice, but it kills the
"static slide deck" deadness; documentary editors do the same to photographs
(the Ken Burns move, dialed down to subliminal). If you make it noticeable
(> ~1.05 over a minute), it stops being texture and becomes a statement —
keep it tiny.

## 4. Title intro: zoom as layout tween

The title opens the video oversized (×1.8) and centered, plays its karaoke,
then **settles into its anchor slot** while the answer box waits. This is not a
`transform: scale()` — the *font size itself* tweens, which is the point:

```tsx
const settle = interpolate(frame, [titlePhase.endFrame, titlePhase.endFrame + settleFrames], [0, 1],
  { easing: easeInOutCubic, ... });

const titleTop      = centerTop + (TITLE_TOP - centerTop) * settle;
const titleFontSize = titleBigSize + (titleSize - titleBigSize) * settle;
const titleWeight   = Math.round(startWeight + (titleWeight - startWeight) * settle); // 900 → 800
```

Because `fontSize` changes per frame, the browser **reflows the text every
frame** — line breaks migrate naturally as the title shrinks, exactly like
type being re-set, which `scale()` (a raster zoom that keeps line breaks
frozen) cannot do. Font weight tweens too (variable-font axis), so the title
literally slims down as it steps out of the spotlight.

Both endpoint sizes come from `fitFontSize` (see below): `titleBigSize` fits
75 % of the frame height at up to `titleSize × sizeBoost`; `titleSize` fits the
anchored title band. The oversized pass uses `min: titleSize` so the intro is
never *smaller* than the landed state.

Sequencing after the title narration ends (`titlePhase.endFrame`):

1. `settleMs` (700 ms): title moves/shrinks to anchor (`easeInOutCubic`).
2. `boxFadeMs` (300 ms): the yellow answer box fades in, dimmed preview text inside.
3. Answer narration starts and the karaoke lights the box up.

`buildTimeline` inserts exactly `settleMs + boxFadeMs` of extra hold after the
title segment, so narration never overlaps the settle.

### Why fixed anchors + text fitting

The layout uses fixed y-anchors (`TITLE_TOP`, `ANSWER_TOP`, detail band) — the
yellow box must never shift when content length varies. Instead, text shrinks:
`lib/fitText.ts` estimates line count with a greedy word-wrap where each word's
width ≈ `chars × fontSize × charWidthRatio`, then walks font sizes downward
until the block fits its band. The ratios deliberately **over-estimate** width
(0.6 for the bold sans title), so a wrong guess errs toward a smaller,
always-safe font. Deterministic, no DOM measurement, same result on every
render worker.

## Easing inventory (`remotion/lib/easing.ts`)

Three cubics cover everything: `easeOutCubic` for entrances (fast → settle),
`easeInCubic` for exits (creep → accelerate away), `easeInOutCubic` for
A-to-B moves like the title settle. Detail lines use the first two for their
slide-in/slide-out. Consistent easing across effects is part of why the video
feels like one hand made it.

## Recipe: add a camera move

1. Compute it as a pure `scale`/`blur` (or `translate`) from `frame`.
2. Compose into `viewScale` by multiplication, `viewBlur` by addition —
   don't add another wrapping `AbsoluteFill`.
3. Keep ambient moves subliminal (≤ 1.5 % scale over the video) and
   transitional moves short (10–15 frames) with cubic easing.
4. For focus effects, make blur non-monotonic (overshoot) — that's what sells
   "lens" over "fade".
5. Check with `pnpm still` at frame 0, mid-video, and `totalFrames - 5`:
   scaling up must never reveal background edges (the bg fill sits *outside*
   the transformed layer for exactly this reason).
