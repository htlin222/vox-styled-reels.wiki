# vox-styled-reels wiki

`vox-styled-reels` turns short medical Q&A "cards" into rendered vertical videos
(Edge-TTS narration + Remotion) and publishes each as a **GitHub Release**
(`card-<id>`), which an hourly cron then posts to Facebook as a **Reel**.
This wiki documents the design, the automation, and the hard-won lessons.

## Start here

| If you want to… | Read |
| --- | --- |
| Understand the visual/animation/audio design of the videos | [Content Production Design](Content-Production-Design) |
| Learn how each effect is built (boil, karaoke, zoom, textures) | [Remotion Effects Cookbook](Remotion-Effects-Cookbook) |
| Understand the full pipeline (deck → issue → card → render → FB) | [Reels → Facebook Pipeline](Reels-to-Facebook-Pipeline) |
| Reuse the "run a CLI tool from CI" approach elsewhere | [Pattern: git-installed CLI as CI/CD](CLI-as-CI-CD-Pattern) |
| Avoid the traps we already hit | [Lessons Learned](Lessons-Learned) |
| See how others build these pipelines + reference repos | [Ecosystem & References](Ecosystem-and-References) |
| Rebuild or clone this for a new domain/platform | [Starting Over: the Blueprint](Starting-Over) |

## At a glance

```
deck.md ──► issues (label: card) ──► cards/<id>.json (LLM draft, zod-gated PR)
                                          │  release-cards.yml (matrix, 1 runner/card)
                                          │    pnpm audio  → Edge-TTS + word timings
                                          │    pnpm render → LongForm + Shorts (Remotion)
                                          ▼
                              card-<id> Release (long/short.mp4, audio.mp3, config.json)
                                          │  post-reel-queue.yml (hourly :17)
                                          ▼
                              Facebook Reel on the Dr. 蜥蜴 Page
```

Three design commitments run through everything:

- **Deterministic production** — seeded randomness, TTS timings snapshotted,
  every published video reproducible bit-for-bit.
- **Durable artifacts between stages** — issue → PR → release; every stage
  re-runnable, no failure strands work.
- **Decoupled distribution** — this repo owns *when and what* to post;
  [`fb-cli`](https://github.com/htlin222/fb-cli) owns *how* to talk to the
  Facebook API. State lives in git (`fb-state` branch), auditable like
  everything else.
