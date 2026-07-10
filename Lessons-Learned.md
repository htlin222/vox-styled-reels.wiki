# Lessons Learned

The non-obvious things that cost real debugging time building this project.
Each is a reusable principle, not just a vox quirk. Split into the
**publishing leg** (release → Facebook) and the **production leg**
(card → video), because they fail in different ways.

---

# Part I — Publishing leg (release → Facebook)

### 1. A protected `main` blocks the bot's write-back

The workflow's `GITHUB_TOKEN` **cannot** push to a protected `main`. Committing
the posted-log back was rejected with:

```
remote: error: GH006: Protected branch update failed for refs/heads/main.
remote: - Required status check "validate" is expected.
 ! [remote rejected] main -> main (protected branch hook declined)
```

A repo admin pushing by hand bypasses the rule; the bot doesn't.

**Fix / principle:** keep workflow-managed state on a **separate unprotected
branch** (`fb-state`) and read/write it via the **Contents API**
(`gh api …/contents/<file>?ref=<branch>`) — never `git push` to the protected
branch. Bonus: state churn never pollutes `main`'s history.

---

### 2. No `actions/checkout` ⇒ `gh` loses repo context

The job doesn't check out the repo (nothing to build locally). Without a `.git`,
`gh release list` failed with `fatal: not a git repository` — and because the
error was swallowed, the queue silently looked **empty** and the job "succeeded"
having done nothing.

**Fix / principle:** pass `-R "$GITHUB_REPOSITORY"` to every `gh release`/`gh api`
call that would otherwise infer the repo from the working directory. And treat a
suspiciously empty result as a red flag, not a success.

---

### 3. `uvx --from git+…` needs the tool repo reachable

`fb-cli` was **private**, so the runner couldn't clone it:

```
fatal: could not read Username for 'https://github.com': terminal prompts disabled
```

The calling repo's `GITHUB_TOKEN` grants access to *itself only*, not to other
private repos.

**Fix / principle:** make the tool repo **public** (it held no secrets — `.env`
was gitignored, verified before flipping), so `uvx --from git+…` clones
anonymously. If it must stay private, inject a read-scoped PAT:
`git+https://x-access-token:${PAT}@github.com/owner/repo`.

---

### 4. Record success *after* the side effect — never before

On the first green-ish run, the reel **published** but the write-back step
failed (lesson #1), leaving the card unrecorded → it would have re-posted next
hour. It didn't cause a dup only because the steps are ordered
**publish → mark-done**: a failed publish fails the job and skips the mark, so
the item retries cleanly.

**Principle:** the order of those two steps *is* the idempotency guarantee. Never
mark work done before the irreversible action has actually succeeded.

---

### 5. Facebook Reels API specifics

- Reels use a **three-phase flow** (start / upload / finish) across
  `graph.facebook.com` **and** `rupload.facebook.com` — not the normal single
  POST. `fb-cli`'s `post-reel` encapsulates it.
- We download the mp4 and upload the **bytes** rather than passing a `file_url`,
  because Meta rejects `file_url`s behind redirects / robots.txt / short-lived
  signatures — which is exactly what a GitHub release download URL is (it 302s to
  a ~1 h signed `githubusercontent.com` URL).
- A published reel's caption **can** be edited afterward via
  `POST /<video_id>?description=…` (verified) — handy for fixing a bad caption.
- Posting to your **own** Page works in the app's Development mode with
  `pages_manage_posts`; no App Review needed for this use case.

---

### 6. GitHub cron is best-effort, not exact — measured: 3.5× slower

`schedule:` runs can be **delayed or silently dropped**, and schedules are
disabled entirely after 60 days of repo inactivity. Not theoretical — measured
on this repo: the hourly (`17 * * * *`) drip actually fired **about every
3.5 hours** (07:53 → 11:19 → 15:01), i.e. the queue drains at ~7/day, not
24/day. Design choices that exist because of this:

- cron minute is `:17`, never `:00` (the most contended slot);
- the queue is **state-driven, not time-driven** — a missed hour just means the
  next tick posts the same oldest card; a double-fire is absorbed by the
  posted-log check (schedules "could execute twice — make your job idempotent").

If exact publish times ever matter, the Reels API's
`video_state=SCHEDULED` + `scheduled_publish_time` is the hedge: batch-upload
ahead of time and let Meta's scheduler do the precise timing.

Because drops are **silent**, a watchdog exists
(`.github/workflows/fb-drip-watchdog.yml`): every 6 h it alerts via a
`fb-watchdog`-labeled issue only on *real* death — unposted cards exist but no
successful post for >12 h (far above throttle noise) — and auto-closes the
issue when the drip recovers. An empty queue is healthy.

---

# Part II — Production leg (card → video)

These lessons live mostly as warnings in the repo's `CLAUDE.md` and code
comments; collected here so they aren't tribal knowledge.

### 7. Edge TTS is free — and flaky from datacenter IPs

`msedge-tts` occasionally returns an **empty stream** from CI (and the wider
edge-tts community has a history of Microsoft breaking it outright — 403 /
token-rotation incidents). Two defenses in `scripts/generate-audio.ts`, both
load-bearing:

1. pre-write `metadata.json = "{}"` so the library's failure-cleanup
   (`unlinkSync`) rejects instead of crashing the whole process;
2. `synthesizeWithRetry` — 3 attempts per segment, linear backoff (`n × 3 s`).

Also: TTS output is **non-deterministic run-to-run** (word timings shift), so
each render snapshots its `timing.json` into `out/<id>/config.json` — the
published video can always be reproduced exactly even though the TTS can't.
Per-segment caching keys on `source.txt`; a segment only re-synthesizes when its
spoken text actually changed.

### 8. `bundle()` ignores `remotion.config.ts`

The single most annoying Remotion footgun: programmatic `bundle()` does **not**
read `remotion.config.ts`, so `publicDir: "assets"` must be passed explicitly in
*every* `bundle()` call (`render.ts`, `still.ts`) — otherwise all static assets
(audio, sfx, textures) 404 at render time. Likewise `entryPoint` must be the
file that literally calls `registerRoot` (`remotion/index.ts`), not `Root.tsx`.

### 9. The `scanHoldIndex` endMs trap

Karaoke word-highlighting must hold the current word until the **next word's
`startMs`** — not de-highlight at the current word's `endMs`. Checking `endMs`
reintroduces flicker during natural inter-word gaps. The function carries a
comment explicitly forbidding the "fix"; this is the canonical example of
encoding a lesson *in the code* so a future refactor can't silently regress it.

### 10. CI token identity is a three-way footgun

Three separate incidents, one root cause — **what identity performs an action
decides which automation reacts to it**:

| Action via `GITHUB_TOKEN` | Consequence | Fix |
| --- | --- | --- |
| open a PR | required `validate` check never triggers → auto-merge deadlocks | open PRs with a PAT (`CARD_PR_TOKEN`) |
| create an issue | author shows as bot → fails the `author == htlin222` guard | create issues with the PAT |
| push to protected `main` | rejected (`GH006`) | state on unprotected `fb-state` branch (lesson #1) |

### 11. Renders are the real test

Unit tests (vitest) cover the pure logic — timeline math, karaoke indexing,
text fitting, marker parsing. But a 404'd asset, an overflowing layout, or a
missing font only surfaces in an actual render. Hence: `pnpm still` for a fast
visual spot-check, a smoke test asserting rendered duration covers total
narration, and the render matrix set to `fail-fast: false` so one bad card
doesn't hide the health of the rest.

Related render-time facts worth knowing: Remotion downloads ~150 MB of Chrome
Headless Shell on first render (cache `node_modules/.remotion` in CI); frames
with SVG turbulence + blur are CPU-heavy so `concurrency: "100%"` is set on
purpose; public-repo runners are 4 vCPU / 16 GB.

### 12. LLM steps: budget tokens, parse leniently, validate strictly

The issue→card LLM step hit Groq's free-tier 6k tokens-per-minute limit in ways
that only show up in bursts: `max_tokens` counts against TPM *as reserved*, so
it's capped at 2000; 429 handling **parses the "try again in 5.14s" hint** from
the error body; multi-card inputs are split into ~3000-char batches. Output goes
through `parseJsonLoose` (strips ```json fences and prose) but then must pass
the **same zod schema as hand-written cards** — lenient in, strict out.

---

### Meta-lesson: prove it, then automate it

We verified each layer before trusting it: posted one reel **manually**, then ran
the workflow via **`workflow_dispatch` with `schedule` disabled**, and only
turned on the hourly cron once a full run was green and the state file updated
correctly. Cheap manual checks caught #2, #3, and #4 before they could run
unattended for hours.
