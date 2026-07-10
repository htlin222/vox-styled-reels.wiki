# Ecosystem & References

How others build automated short-video pipelines, where our approach sits in
that landscape, and the references worth reading before touching this stack.
(Star counts verified 2026-07; links checked live.)

---

## Where vox sits in the landscape

| Project | Stars | Stack | Publishes how? |
| --- | --- | --- | --- |
| [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | ~97 k | Python, MoviePy/FFmpeg, stock footage, LLM script, edge-tts/Azure | **doesn't** — stops at the MP4 |
| [MoneyPrinterV2](https://github.com/FujiwaraChoki/MoneyPrinterV2) | ~31 k | Python | TikTok via session **cookies** / third-party API |
| [RedditVideoMakerBot](https://github.com/elebumm/RedditVideoMakerBot) | ~12.5 k | Python, screenshots + TTS + gameplay bg | mostly manual; forks add **browser automation** |
| [short-video-maker](https://github.com/gyoridavid/short-video-maker) | ~1.2 k | **Remotion** + Kokoro TTS + whisper.cpp + Pexels, REST/MCP server in Docker | doesn't — returns the file |
| [AI-Youtube-Shorts-Generator](https://github.com/SamurAIGPT/AI-Youtube-Shorts-Generator) | ~4 k | Whisper + LLM highlight-cut of long video | doesn't |
| [tiktok-uploader](https://github.com/wkaisertexas/tiktok-uploader) | ~750 | Playwright | TikTok via **cookies** |
| **vox-styled-reels** | — | Remotion + Edge-TTS in GitHub Actions | **official Graph API from CI, git-audited state** |

The pattern in the wild: big generation projects **stop at the MP4**; the ones
that do publish mostly rely on **fragile browser cookies**. The niche this repo
fills is the unglamorous last mile — *official API + stateless CI + state in
git* — which is exactly the part that keeps running unattended.

`short-video-maker` is the closest architectural cousin (same Remotion core),
but as a long-running Docker server; ours is ephemeral CI jobs with durable
artifacts (releases) between them.

---

## Remotion in CI: the tiers

1. **GitHub Actions, single runner** *(what we do)* — officially documented
   ([SSR guide](https://www.remotion.dev/docs/ssr) even shows the
   Actions-with-props-file recipe). Public-repo runners are 4 vCPU / 16 GB.
   Slowest tier, zero infra.
2. **[Remotion Lambda](https://www.remotion.dev/docs/lambda)** — chunks the
   composition across parallel AWS Lambdas and stitches; pennies per video.
   The documented escape hatch if renders outgrow Actions minutes — same
   codebase, different `render` call. ([SSR options compared](https://www.remotion.dev/docs/compare-ssr))
3. **Self-hosted render server** — e.g.
   [remotion-render-server](https://github.com/Creativ-Studio/remotion-render-server);
   only worth it with sustained volume or a GPU.

Render-time facts that matter in CI:

- Stick with the default **chrome-headless-shell** (faster for CPU-bound
  renders, fewer deps than Chrome-for-Testing/GPU mode).
- `offthreadVideoCacheSizeInBytes` defaults to **half of system RAM** — cap it
  on shared runners.
- **CJK fonts**: bare CI images render Chinese as tofu (□). Bundle fonts with
  the repo (`@remotion/fonts` / local webfonts) or install `fonts-noto-cjk` —
  the single most common headless-render bug for Chinese content.
- Remotion is free for individuals and companies ≤3 people; larger companies
  need a [company license](https://www.remotion.dev/license).

Official templates worth mining:
[template-tiktok](https://github.com/remotion-dev/template-tiktok) (word-by-word
captions via whisper.cpp) and
[template-audiogram](https://github.com/remotion-dev/template-audiogram).
Notably there's **no substantial official TTS template** — community examples
([Azure](https://github.com/FelippeChemello/Remotion-TTS-Example),
[Google](https://github.com/thecmdrunner/remotion-gtts-template)) are small.
Our card→TTS→timeline pipeline is more built-out than the reference material,
which is why it's documented here.

---

## TTS & caption-sync strategies

Two ways to get word-level caption timing:

**A. TTS-native timestamps** *(what we do — no ASR pass needed)*

| Engine | Timing | Notes |
| --- | --- | --- |
| **edge-tts / msedge-tts** | WordBoundary events | free, no key; **unofficial** — Microsoft has broken it repeatedly (403/token incidents). Fine for hobby scale with retries; not a production dependency |
| Azure Speech (official) | word-boundary events | the paid, stable version of the same voices |
| [ElevenLabs with-timestamps](https://elevenlabs.io/docs/api-reference/text-to-speech/convert-with-timestamps) | char/word alignment | best quality; also a dedicated forced-alignment API |
| Google Cloud TTS v1beta1 | `<mark>` timepoints | mark-level only, not per-word |
| OpenAI TTS | **none** | needs strategy B |

**B. Whisper forced alignment** — run whisper.cpp with word timestamps over the
generated audio (Remotion blesses this via `@remotion/install-whisper-cpp` →
`createTikTokStyleCaptions()`). Costs a 1.5 GB model download (cache it) and
±200 ms typical accuracy.

**Rule of thumb:** when you already know the exact narration text (we do — it's
the card), TTS-native timestamps or forced alignment beat re-transcription.
Whisper is the fallback for timestamp-less engines.

---

## Publishing to Meta: facts to design around

- **Reels API: 30 API-published posts per 24 h *moving* window** (not a daily
  reset) — [reels-publishing doc](https://developers.facebook.com/documentation/video-api/guides/reels-publishing).
  Meta explicitly says apps doing scheduled publishing must self-enforce rate
  limits. Our 1/hour cron (≤24/day) enforces it by cadence.
- The same API supports `video_state=DRAFT|SCHEDULED|PUBLISHED` +
  `scheduled_publish_time` — batch-upload with Meta-side scheduling is the
  hedge if exact publish times ever matter.
- General Graph limits ride in response headers (`X-App-Usage`,
  `X-Business-Use-Case-Usage`) — `fb-cli`'s `make limits` reads them.
- For comparison: Instagram's content-publishing cap is 100/24 h with a
  dedicated quota-check endpoint.
- Low-code alternatives (Buffer, n8n flows, Post Bridge) hide token management
  but add a paid dependency and lose git-auditable state. Custom CI + Graph API
  keeps everything reviewable in-repo — the trade we chose.

## GitHub Actions as a scheduler: know its limits

- `schedule:` is **best-effort**: 30–60 min delays at peak, silent drops under
  load, and schedules are **disabled after 60 days of repo inactivity**.
- Never schedule on `:00` (most contended minute) — ours runs at `:17`.
- Design jobs **idempotent** (they "could execute twice"); our posted-log check
  absorbs both double-fires and made-up missed hours.
- If drift becomes unacceptable: external scheduler (Cloudflare Workers cron →
  `workflow_dispatch`) or Meta-side `SCHEDULED` publishing.
- Silent failures need a watchdog: a freshness check that alerts when the last
  successful post is older than expected is the standard remedy — implemented
  here as `fb-drip-watchdog.yml` (issue-based alerting, auto-close on
  recovery).
