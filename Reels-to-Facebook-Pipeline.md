# Reels → Facebook Pipeline

Every `card-*` GitHub Release in this repo is auto-published to the **Dr. 蜥蜴**
Facebook Page as a **Reel**, one per hour, with no local machine involved.

- Workflow: [`.github/workflows/post-reel-queue.yml`](../blob/main/.github/workflows/post-reel-queue.yml)
- Tool: [`fb-cli`](https://github.com/htlin222/fb-cli) `post-reel`, installed via `uvx`
- Reusable recipe behind it: [CLI-as-CI/CD Pattern](CLI-as-CI-CD-Pattern)

---

## How it works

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
