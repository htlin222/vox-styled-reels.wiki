# Content Production Design

How a card JSON becomes a finished video: the visual language, the animation
system, and the TTS-driven audio/caption sync. This is the *design rationale*
page — for the build/publish mechanics see [Reels → Facebook Pipeline](Reels-to-Facebook-Pipeline).

---

## 1. The card is the contract

Everything downstream is derived from one strict JSON file (`cards/<id>.json`,
zod-validated with `.strict()` in `remotion/lib/cardSchema.ts`):

| Field | Role on screen | Role elsewhere |
| --- | --- | --- |
| `id` | — | filename ⇔ id (enforced), release tag `card-<id>` |
| `section` / `topic` | header breadcrumb | — |
| `author` | header + scramble-in outro | — |
| `title` | the question — oversized karaoke intro | release title, spoken first |
| `answer` | the yellow answer box | spoken second |
| `detail[]` | bullets revealed one at a time | spoken in order |
| `releaseNote` | — | GitHub Release body **and** the Facebook Reel caption |

`**word**` inside any text = a *marker directive*: spoken as plain text, drawn
as a red hand-drawn marker stroke on screen. Markers are visual-only — the TTS
input strips them.

**Design lesson:** one strict schema with the id⇔filename invariant means every
later stage (audio, render, release, FB caption) can trust its input and stay
dumb. Validation happens once, at the PR gate.

## 2. Visual language: "paper collage" Bauhaus

One composition design, two cuts: `LongForm` 1920×1080 and `Shorts` 1080×1920
(both 30 fps; Shorts adds a 900×1350 safe-zone so platform UI never covers
content). All knobs live in `remotion/theme.defaults.ts`, overridable via
`config.toml`.

- **Palette** — Bauhaus/Itten primary triad on paper: off-white `#F5F2E8` bg,
  ink `#111`, marker red `#C8302A`, answer-box yellow `#E8C018`, header blue
  `#1E3878`.
- **Print artifacts sell the look** — grid-paper background, seeded
  paper-fiber turbulence (multiply-blended), boiling film grain, soft vignette,
  and a *misregistration shadow* under the answer box
  (`8px 8px 0` red + `-8px -8px 0` blue — a silkscreen miss).
- **Typography** — Noto Sans body; the answer box **re-letters on every detail
  reveal**, cycling a 15-font transitional-serif pool (Lora, Spectral,
  Vollkorn…) picked deterministically. Only the 400 latin weight of each font
  is loaded to keep render-time font requests cheap.
- **Fixed anchors, shrinking text** — the answer box must never move. Layout
  positions are constants; when text is long it *shrinks to fit*
  (`lib/fitText.ts`), with character-width ratios deliberately over-estimated
  so a wrong guess errs toward a smaller-but-safe font.

## 3. Animation system

No `spring()` anywhere — everything is `interpolate` + cubic easings, and
everything random is **seeded** (`random(seed)`, never `Math.random`) so every
render of the same inputs is pixel-identical.

| Technique | What it does | Where |
| --- | --- | --- |
| Title intro | karaoke plays centered at 1.8× size, then font-size + position tween down into the header slot; the browser re-wraps lines naturally as size shrinks | `LongForm.tsx` |
| Autofocus open/close | whole-frame zoom 1.05→1 while blur "hunts" through multi-stop interpolation, mirrored at the end | `lib/opening.ts` |
| Push-in | imperceptible 1→1.015 scale across the whole video | camera drift |
| **Boil** | sub-pixel per-word jitter re-rolled at 10 fps, seeded per word — makes type feel hand-drawn | `lib/boil.ts` |
| Marker stroke | wobbly 9-segment SVG polyline revealed via `clipPath` inset over 280 ms | `MarkerText.tsx` |
| Scramble-in | text resolves char-by-char from a random charset (outro author) | `lib/scramble.ts` |
| Detail reveal | translateY + opacity, 60 px over 8 frames, pop SFX on each | compositions |

**Design lesson:** determinism is a feature, not a constraint. Seeded jitter
gives the hand-made feel *and* reproducible renders — `out/<id>/config.json`
snapshots timing + theme + git commit, so any published video can be re-rendered
exactly.

## 4. Audio: TTS drives everything

**Engine:** Microsoft Edge TTS (`msedge-tts`, voice `en-US-AvaNeural`) — free,
no API key, **returns word-boundary timestamps**, which is the whole reason it
works so well here.

The narration is one TTS segment per field (`title`, `answer`, `detail-0…n`),
markers stripped. Per segment we keep `audio.mp3` + word timings; per card,
`timing.json` aggregates `{word, startMs, endMs, marked}` for every word.

**Video length is derived, never set.** `buildTimeline` lays segments
back-to-back: segment frames = `durationMs → frames`, plus a 300 ms gap after
each detail, a hold after the title (700 ms settle + 300 ms box fade), and a
1.5 s end-hold + 2.5 s music tail. Remotion's `calculateMetadata` reads
`timing.json` at composition time — there is no hardcoded duration anywhere.

**Mix:**
- Background music ducks under narration at volume 0.05, **swells to 0.28 over
  500 ms the moment narration ends**, then fades across the tail — a cheap,
  reliable "outro feel" with no audio engineering.
- SFX: a "tink" at frame 0, a "pop" at title-end and each detail reveal.
- The shipped `audio.mp3` is extracted from the rendered `long.mp4` (Remotion's
  bundled ffmpeg), so it's the full mix, not raw TTS.

## 5. Caption sync: real timestamps + one subtle trick

Captions are karaoke-style: the active word is fully opaque, upcoming words are
dimmed at 0.35. The active word is computed per-frame from the segment-local
clock (`(frame - segmentStart)/fps * 1000`) against the word timings.

The subtle trick — **`scanHoldIndex` ignores `endMs` on purpose**: a word stays
"active" until the *next* word's `startMs`, rather than de-highlighting when its
own `endMs` passes. This kills the flicker during inter-word gaps. The code
carries a comment forbidding anyone from "fixing" it — see
[Lessons Learned](Lessons-Learned).

Shorts use `RollingCaption` (14-words-per-chunk rolling window) instead of full
paragraphs, same hold logic.

## 6. Where content comes from (upstream of the card)

Two entry paths, both landing in `cards/*.json` via PR:

```
deck.md ──(deck-to-issues.yml, deterministic parse)──►  one GitHub issue per card (label: card)
issue   ──(issue-to-card.yml, LLM)──►  cards/<id>.json PR ──auto-merge──► release-cards.yml
```

- **deck → issues** is deliberately *not* LLM: a markdown deck is split into
  cards by normalizing lines and matching `title/answer/detail` labels.
  Deterministic parse = no hallucination in the fan-out step.
- **issue → card** *is* LLM (any OpenAI-compatible endpoint; Groq
  `llama-3.1-8b-instant` by default, with a Cloudflare Workers-AI shim as
  fallback provider). Output is validated against the same zod schema — the LLM
  is allowed to draft, never to bypass validation. `temperature 0.2`, JSON
  mode, and the prompt pins casing rules for medical terms (CMV, HSCT, IU/mL).

**Design lesson:** use the LLM only at the boundary where fuzzy text becomes
structured data, validate its output with the same schema as hand-written
input, and keep every other stage deterministic.
