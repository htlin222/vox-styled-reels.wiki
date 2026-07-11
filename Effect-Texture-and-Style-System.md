# Effect: Texture & Style System

The "printed educational poster" look is a stack of cheap, layered treatments
over a disciplined theme system. This page covers the theme pipeline, each
texture layer, and the smaller signature moves (misregistration shadow,
scramble reveal, progress wipe, music envelope).

## The theme pipeline

Every color, size, timing, and effect strength lives in **one** object:

```
remotion/theme.defaults.ts   ← every knob + its default (edit only to ADD a knob)
        ▲ deep-merged over by
config.toml                  ← repo-root overrides, comments quote each default
        │  pnpm sync-config
remotion/config.generated.json  ← baked artifact (never hand-edit)
        │
remotion/theme.ts            ← merges & re-exports as `theme`
```

Consumers just `import { theme }`. Rules that keep this sane:

- **No magic numbers in components.** If a value might ever be tuned, it's a
  theme knob. Effects take `theme` (or read specific keys), which also makes
  the pure-function libs (`boil.ts`, `opening.ts`, `scramble.ts`) trivially
  testable — tests pass a stub theme.
- Change behavior via `config.toml` + `pnpm sync-config`; add brand-new knobs
  in `theme.defaults.ts`; never touch `config.generated.json`.

### The palette

Bauhaus primary triad (Itten) plus a warm neutral:

| Role | Hex | Use |
| --- | --- | --- |
| `bg` | `#F5F2E8` | off-white paper base |
| `ink` | `#111111` | all text |
| `marker` | `#C8302A` | red — marker underlines |
| `answerBg` | `#E8C018` | yellow — the answer box |
| `header` | `#1E3878` | blue — header band |

Everything on screen resolves to these five. The red/blue pair returns in the
answer-box shadow (below) — reusing palette colors in effects is what makes the
look coherent.

## The texture stack (back to front)

```
bg color → GridBackground → PaperTexture → [content] → GrainOverlay → Outro → Vignette
```

### GridBackground — graph paper with hand-placed dots

Two 1 px `linear-gradient`s (one horizontal, one vertical, `backgroundSize:
40px 40px`) draw the grid for free — no SVG lines. On top, an SVG scatters dots
at grid intersections:

```ts
if (random(`grid-dot-show-${i}-${j}`) > dotChance) return null;      // ~45% of intersections
const r = dotMinRadius + random(`grid-dot-${i}-${j}`) * (dotMaxRadius - dotMinRadius);
```

Seeds contain only the cell coordinates — **no frame** — so the dots are static:
random in space, frozen in time. Same idea as the boil clock, opposite setting.

### PaperTexture — static fiber

SVG `feTurbulence` fractal noise at **low** frequency (`0.012 0.02`, 4 octaves)
with a **fixed seed** (`theme.paper.seed`), `mixBlendMode: multiply`, opacity
0.06. Multiply darkens only — it reads as mottle *in* the paper stock. The
asymmetric x/y frequency stretches the noise slightly horizontal, like paper
grain.

### GrainOverlay — boiling film grain

Same `feTurbulence` primitive, opposite parameters: **high** frequency (0.9,
2 octaves), `mixBlendMode: overlay` (lightens and darkens → video noise, not
paper), and — the key line —

```ts
const seed = frame % 100;   // new noise field every frame
```

Re-seeding per frame makes the grain *boil* like film. The `% 100` keeps seeds
in a small cycle (imperceptible; noise fields don't read as looping).
`feColorMatrix saturate 0` keeps both textures monochrome — colored noise reads
as broken video.

The component takes `id`, `opacity`, `radius` props so it can be reused
locally: the yellow answer box embeds its own `GrainOverlay` (opacity 0.35,
rounded corners) so the box looks silkscreen-printed, and the Outro runs a
heavier pass (0.14) for the Vox-logo feel. **Each instance needs a unique
filter `id`** — duplicate SVG filter ids in one document silently break.

### Vignette — soft edge falloff

A radial gradient, transparent center to `rgba(0,0,0,0.18)` edges, drawn
*outside* the content fade so it also grades the outro. Cheap lens realism.

## Signature small moves

### Print-misregistration shadow

The answer box's shadow is two hard (non-blurred) `box-shadow`s in the brand
red and blue, offset in *opposite* directions:

```ts
answerShadow: "8px 8px 0 rgba(200,48,42,0.4), -8px -8px 0 rgba(30,56,120,0.3)"
```

Zero blur radius is what makes it read as a second/third silkscreen pass that
missed registration, rather than a drop shadow. Steal this: hard offset
shadows in your palette colors = instant print feel.

### Scramble reveal (`remotion/lib/scramble.ts`)

The outro name resolves left-to-right from flickering glyphs:

```ts
const resolveAt = ((i + 1) / chars.length) * durationFrames;  // char i locks at its share of the duration
if (localFrame >= resolveAt) return ch;
const idx = Math.floor(random(`scramble-${i}-${Math.floor(localFrame)}`) * charset.length);
```

Per-character resolve deadlines make the reveal sweep; seeding by
`(position, frame)` makes unresolved chars flicker every frame yet stay
deterministic. Spaces pass through so word shapes are readable mid-scramble.
The charset mixes letters with `#%&@` for a dash of terminal noise.

### Progress dots — clip-path wipe

The active dot fills via `clipPath: inset(0 ${(1 - wipeT) * 100}% 0 0)` over
`wipeFrames` (5) — a left-to-right wipe, echoing the marker draw-on. Note the
pattern: **clip-path is the house technique for "drawing on" anything**
(marker stroke, progress dot), because it animates reveal without touching
layout.

### Music envelope (`remotion/lib/musicVolume.ts`)

Four linear phases as a pure function of frame: fade-in (0 → `low` 0.05),
quiet bed under narration, swell to `high` (0.28) over 500 ms once the
voice-over ends, then a long fade to 0 across the music tail. The swell is the
emotional button at the end of every video; the timeline explicitly reserves
`endHoldMs + musicTailMs` for it.

### Detail line transitions

Each detail slides up 60 px into place (`easeOutCubic`, 8 frames) and exits
upward with a fade (`easeInCubic`) as the next one enters — a vertical
conveyor. Enter/exit offsets are two clamped `interpolate`s summed into one
`translateY`, so a line mid-enter can never also be mid-exit.

### SFX punctuation

A `Tink` at frame 0, a `Pop` when the title lands and on each detail reveal —
5-frame `<Sequence>`s with `<Audio>`. Sound punctuation makes the cuts feel
intentional; keep them short and quiet.

## Recipe: restyle without breaking the system

1. Palette: swap the five `colors` in `config.toml` — the shadow colors in
   `answerShadow` should be recomputed from your new red/blue equivalents.
2. Texture intensity: `grain.opacity`, `paper.opacity`, `vignette.opacity` —
   all sit at 0.06–0.18; doubling any one changes the mood dramatically.
3. Motion feel: `boil.*` and `marker.*` for hand-drawn-ness,
   `opening.*`/`camera.pushInScale` for camera feel.
4. Run `pnpm sync-config`, then `pnpm still` a title frame, an answer frame,
   and the outro before committing — texture changes interact (grain over
   paper over grid) and only a rendered frame shows the sum.
