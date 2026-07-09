# vox-styled-reels wiki

`vox-styled-reels` turns short medical Q&A "cards" into rendered vertical videos
(TTS audio + Remotion) and publishes each as a **GitHub Release** (`card-<id>`).
This wiki documents the **automation** layered on top of that — most notably how
those releases are auto-posted to Facebook — and the reusable practices behind it.

## Start here

| If you want to… | Read |
| --- | --- |
| Understand how cards get posted to Facebook as Reels | [Reels → Facebook Pipeline](Reels-to-Facebook-Pipeline) |
| Reuse this "run a CLI tool from CI" approach elsewhere | [Pattern: git-installed CLI as CI/CD](CLI-as-CI-CD-Pattern) |
| Avoid the traps we already hit | [Lessons Learned](Lessons-Learned) |

## At a glance

```
cards/*.json ──(release-cards.yml)──► card-<id> Release  ──(post-reel-queue.yml, hourly)──► Facebook Reel
                                       long/short.mp4                                        Dr. 蜥蜴 Page
                                       audio.mp3, config.json
```

- **Content build** — `release-cards.yml` renders each card and publishes its
  assets to a per-card Release. (Pre-existing; not covered in depth here.)
- **Distribution** — `post-reel-queue.yml` drips those releases to Facebook as
  Reels, one per hour, using the external CLI
  [`fb-cli`](https://github.com/htlin222/fb-cli) installed straight from git.

The distribution layer is deliberately **decoupled**: this repo owns *when and
what* to post; `fb-cli` owns *how* to talk to the Facebook Graph API. Neither
knows the other's internals.
