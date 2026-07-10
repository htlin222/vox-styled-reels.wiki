# Reels → Facebook Pipeline

Every `card-*` GitHub Release in this repo is auto-published to the **Dr. 蜥蜴**
Facebook Page as a **Reel**, one per hour, with no local machine involved.

- Workflow: [`.github/workflows/post-reel-queue.yml`](../blob/main/.github/workflows/post-reel-queue.yml)
- Tool: [`fb-cli`](https://github.com/htlin222/fb-cli) `post-reel`, installed via `uvx`
- Reusable recipe behind it: [CLI-as-CI/CD Pattern](CLI-as-CI-CD-Pattern)
- How the videos themselves are designed: [Content Production Design](Content-Production-Design)

---

## The full journey (idea → Facebook)

Five workflows chain from a markdown deck all the way to a published Reel, each
stage handing off through a durable GitHub artifact (issue, PR, release):

```
deck.md (issue, label "deck")
  │ deck-to-issues.yml — deterministic markdown parse, one issue per card
  ▼
issue (label "card")
  │ issue-to-card.yml — LLM drafts cards/<id>.json, zod-validated, PR + auto-merge
  ▼
cards/<id>.json on main
  │ release-cards.yml — matrix: one runner per card
  │   pnpm audio  → Edge-TTS narration + word timings (timing.json)
  │   pnpm render → LongForm 1920×1080 + Shorts 1080×1920 (Remotion, h264)
  ▼
card-<id> Release (long.mp4 / short.mp4 / audio.mp3 / config.json)
  │ post-reel-queue.yml — hourly cron (:17)
  ▼
Facebook Reel on the Dr. 蜥蜴 Page
```

| Stage | Trigger | Human in the loop? |
| --- | --- | --- |
| deck → issues | label `deck` on an issue | writes the deck |
| issue → card PR | label `card` (author-guarded) | none — auto-merge when `validate` passes |
| card → release | push to `main` touching `cards/*.json` | none |
| release → FB | hourly cron | none (pause = disable workflow) |

A live progress comment on the originating issue ticks through
`generate → pr → merge → audio → render → release → 🎉` so each card's journey
is observable from the issue itself.

**Why hand off through releases instead of one mega-workflow?** Each stage is
independently re-runnable (`workflow_dispatch` everywhere), a failure strands
nothing (the artifact of the previous stage survives), and the FB drip can
consume the backlog at its own rate-limited pace regardless of how fast cards
are produced.

---

## The publish leg (release → FB)

```
release-cards.yml  ──►  card-<id> Release (long.mp4 / short.mp4 / audio.mp3 / config.json)
                                    │
        hourly cron (:17)           ▼
post-reel-queue.yml ──►  pick oldest card-* release NOT in fb-posted.txt
                         ├─ gh release download <tag> -p short.mp4
                         ├─ caption = release title + note ("---" footer stripped)
                         ├─ uvx --from git+github.com/htlin222/fb-cli fb-cli post-reel short.mp4 "<caption>"
                         └─ append <tag> to fb-posted.txt on the `fb-state` branch
```

| Decision | Choice | Why |
| --- | --- | --- |
| **Queue** | all `card-*` releases, oldest first | backlog drains chronologically |
| **Asset** | `short.mp4` (9:16, ~30 s) | the reel-shaped render; `long.mp4` is ignored |
| **Caption** | release **title** + blank line + **note** | note = the card's `releaseNote`; the `---`-and-below build footer is stripped |
| **Posted log** | `fb-posted.txt` on the **`fb-state`** branch | single source of truth for "already posted"; on a *separate* branch on purpose — see [Lessons Learned](Lessons-Learned) |
| **Cadence** | 1 reel / hour (cron `:17`) | Reels API allows 30 API posts / rolling 24 h; ≤24/day stays safe |

---

## Runbook

**Pause the drip** — comment out the `schedule:` block (keep `workflow_dispatch`),
or disable the workflow in the **Actions** tab.

**Post one now** — Actions tab → *Post one reel to FB (hourly queue)* → *Run
workflow*. Posts the next oldest unposted card.

**See what's already posted**
```sh
gh api "repos/htlin222/vox-styled-reels/contents/fb-posted.txt?ref=fb-state" \
  --jq '.content' | base64 --decode
```

**Re-post or skip a card** — edit `fb-posted.txt` on the **`fb-state`** branch:
delete a line to make that card eligible again; add a line to skip it.

**Fix a caption after posting** — reels are editable:
`POST /<video_id>?description=...` (fb-cli can do this; the id is in the run log).

**Rotate the Facebook token** — update the `FB_PAGE_ACCESS_TOKEN` repo secret
(Settings → Secrets and variables → Actions). Re-derive it locally with
`make auth` in fb-cli when it expires (page token dies on app-revoke / password
change).

**Monitoring** — `fb-drip-watchdog.yml` (every 6 h) opens a `fb-watchdog`
issue if unposted cards exist but nothing has posted for >12 h, and auto-closes
it on recovery. If that issue appears, check in order: token expired → workflow
failing (see its recent runs) → GitHub disabled the schedule (60-day
inactivity). Test the alert path anytime with *Run workflow* →
`simulate_stale: true`. Note GitHub throttles cron heavily — the hourly drip
actually fires ~every 3.5 h, which is why the alert threshold is 12 h.

---

## Configuration

**Secrets** (Settings → Secrets and variables → Actions):

| Secret | Purpose |
| --- | --- |
| `FB_PAGE_ID` | target Facebook Page id |
| `FB_PAGE_ACCESS_TOKEN` | permanent Page access token used for posting |

No Cloudflare worker, OAuth, or user token is needed in CI — day-to-day posting
uses only the Page token, and `fb-cli` reads `FB_*` env vars directly (secrets →
`env:` → tool).

**Branches**

| Branch | Role |
| --- | --- |
| `main` | code + workflows (protected: requires the `validate` check) |
| `fb-state` | holds only `fb-posted.txt`; unprotected so the Action can write it |
