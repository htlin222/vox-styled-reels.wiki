# Effect: Karaoke Sync

Words light up exactly as the narrator speaks them. No manual keyframing —
the sync is a byproduct of how the audio is generated. This page walks the full
chain: TTS word timings → frame math → the hold rule that makes it robust →
the on-screen treatment.

## 1. Where the timings come from

`scripts/generate-audio.ts` synthesizes each segment (title / answer / each
detail) with **msedge-tts**, which streams `WordBoundary` metadata alongside the
audio. `remotion/lib/timing.ts` converts it:

```ts
export function ticksToMs(ticks: number): number {
  return ticks / 10_000;   // Edge TTS offsets are in 100-nanosecond ticks
}

export function parseWordTimings(raw): WordTiming[] {
  return raw.Metadata.filter((m) => m.Type === "WordBoundary").map((m) => ({
    word: m.Data.text.Text,
    startMs: ticksToMs(m.Data.Offset),
    endMs: ticksToMs(m.Data.Offset + m.Data.Duration),
  }));
}
```

The result is `remotion/audio/<id>/timing.json`: per segment, an `audioPath`,
`durationMs`, and a `words: WordTiming[]` array. Compositions never guess when
a word is spoken — they read it.

> **Determinism note:** Edge TTS output varies run to run (slightly different
> timings each synthesis). That's why `out/<id>/config.json` snapshots the
> timing — restoring it reproduces a render exactly. Never hardcode frame
> numbers derived from one TTS run.

## 2. Frame → milliseconds → active word

At render time the composition converts the current frame to milliseconds
**local to the segment's audio**, because each segment's `<Audio>` starts at its
phase's `startFrame`:

```tsx
// LongForm.tsx — the answer's audio starts at answerPhase.startFrame
currentMs={((frame - answerPhase.startFrame) / fps) * 1000}
```

Then finding the active word is one call:

```ts
// remotion/lib/karaoke.ts
export function activeWordIndex(words: WordTiming[], currentMs: number): number {
  return scanHoldIndex(words, currentMs, -1);
}
```

## 3. `scanHoldIndex` — the load-bearing rule

```ts
// remotion/lib/scanHoldIndex.ts
export function scanHoldIndex(items, currentMs, beforeFirst) {
  // Deliberately ignores endMs: holding on an item until the NEXT item's
  // startMs is what makes "stay on the current item during a gap" work.
  if (items.length === 0) return -1;
  if (currentMs < items[0].startMs) return beforeFirst;
  let result = 0;
  for (let i = 0; i < items.length; i++) {
    if (items[i].startMs <= currentMs) result = i;
    else break;
  }
  return result;
}
```

The subtlety that matters: **`endMs` is ignored on purpose.** TTS word timings
have gaps — pauses at commas, breaths, inter-word silence. If the active index
were "the word whose `[startMs, endMs]` contains `currentMs`", then during
every gap *no* word would be active and the highlight would flicker off. The
hold rule — *an item stays active until the next item starts* — makes the
highlight survive gaps for free.

This function was extracted precisely because the gap bug was fixed twice
independently (in karaoke and captions) before being unified. **Do not "fix" it
to check `endMs`** — the comment in the source says the same.

The `beforeFirst` parameter is the only behavior difference between consumers:

- Karaoke passes `-1` → before the first word starts, *nothing* is lit.
- Captions (`remotion/lib/captions.ts`, Shorts' `RollingCaption`) pass `0` →
  the first caption chunk is visible immediately, since an empty caption band
  looks broken.

## 4. The on-screen treatment (`KaraokeText.tsx`)

```tsx
const active = activeWordIndex(words, currentMs);
// per word i:
opacity: i <= active ? 1 : 0.35
```

- **Past + current words: full ink. Future words: 35 % opacity.** Dimmed —
  not hidden — so the viewer can read ahead, Vox-explainer style. There is no
  opacity animation; because `active` advances word-by-word at TTS-driven
  times, the pop from 0.35 → 1 *is* the animation.
- Each word also gets the [boil jitter](Effect-Boil-and-Marker-Wiggle) when
  `boil` is set, and `**marked**` words compute a `drawProgress` from
  `(currentMs - w.startMs) / theme.marker.drawMs` that sweeps the red underline
  on as the word is spoken.

Audio and highlight can't drift apart because both are derived from the same
two numbers: the segment's phase `startFrame` (from `buildTimeline`) and the
word's `startMs` (from timing.json). The `<Audio>` element starts at the phase
frame; the highlight math subtracts the same phase frame.

## 5. Timeline placement (`remotion/lib/useCardTimeline.ts`)

`buildTimeline` lays segments back-to-back from the *measured* audio durations:

```ts
for (const segment of timing.segments) {
  const durationFrames = Math.round((segment.durationMs / 1000) * theme.fps);
  phases.push({ key: segment.key, startFrame: cursor, endFrame: cursor + durationFrames });
  cursor += durationFrames + gapFrames;           // detailGapMs breathing room
  if (segment.key === "title") cursor += titleHoldFrames;  // title settle + answer-box fade
}
```

plus an end hold and music tail after the last segment. Every frame position in
the video derives from `timing.json` — change the narration text and the whole
timeline re-flows automatically.

## Recipe: karaoke for a new element

1. Get word-level timings from your TTS (or forced alignment) into
   `{ word, startMs, endMs }[]`.
2. Place the audio in a `<Sequence from={startFrame}>`, and compute
   `currentMs = ((frame - startFrame) / fps) * 1000`.
3. `scanHoldIndex(words, currentMs, -1)` for the active index — resist the urge
   to use `endMs`.
4. Style words by `i <= active`, with future words dimmed rather than hidden.
5. Snapshot the timing file alongside the render if you need reproducibility.

Tests: `remotion/lib/scanHoldIndex.test.ts` and `karaoke.test.ts` pin the hold
rule (gap between words keeps the previous word active, before-first returns
`beforeFirst`, empty list returns −1). Extend those if you change consumers.
