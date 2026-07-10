# Starting Over: the Blueprint

If we rebuilt this pipeline from scratch (or cloned it for a new content
domain / platform), this is the order to build in, the decisions to keep, the
ones to revisit, and the traps to pre-empt. Distilled from
[Lessons Learned](Lessons-Learned) + the
[ecosystem research](Ecosystem-and-References).

---

## Keep these decisions (they earned their place)

1. **One strict schema as the contract.** A zod-validated card with an
   id⇔filename invariant lets every downstream stage stay dumb. Validate once
   at the PR gate; trust everywhere after.
2. **Audio drives video duration.** TTS word timings → timeline → frame count.
   Never hardcode a duration; never estimate text length.
3. **Deterministic renders.** Seeded randomness only; snapshot
   `timing + theme + git commit` per render so anything published is exactly
   reproducible.
4. **Durable artifacts between stages** (issue → PR → release). Each stage
   independently re-runnable, each failure strands nothing.
5. **State-driven queue, not event-driven posting.** List candidates − posted
   set = work. Immune to cron drift, double-fires, and backlogs.
6. **Publish → then record.** The step order *is* the idempotency guarantee.
7. **Official platform APIs from CI**, secrets → env vars, tool decoupled from
   content repo. No browser cookies, no third-party posting SaaS.
8. **LLM only at the fuzzy boundary** (prose → JSON), lenient parse, strict
   validate with the *same* schema as human input.

## Revisit these (they were pragmatic, not optimal)

| Current choice | Why it was fine | What to do differently at rebuild |
| --- | --- | --- |
| **Edge TTS (unofficial)** | free, word timestamps, no key | budget for an official engine with timestamps (Azure Speech or ElevenLabs `with-timestamps`); keep the retry + cache scaffolding regardless |
| **GitHub cron as the only scheduler** | zero infra | fine at 1/hour; if timing matters, batch-upload with Meta's `video_state=SCHEDULED` or fire `workflow_dispatch` from an external cron |
| **No watchdog on the drip** *(since fixed — `fb-drip-watchdog.yml`)* | didn't exist yet | add a freshness check from day one: alert when the newest successful post is older than N hours while a backlog exists (silent cron drops are the failure mode you won't see); auto-close the alert on recovery |
| **Rate limit enforced by cadence only** | 1/hour ≪ 30/24h | if cadence ever rises, track post timestamps in the state file and enforce the *moving* 24 h window client-side |
| **Flat-file posted log** | trivially auditable | still right at this scale; only outgrow it when there are multiple writers or per-item metadata |
| **English-only rendering path** | content is English | for CJK content, bundle fonts in-repo on day one (tofu in headless Chromium is the #1 render bug) |

## Build order (each step verifiable before the next)

The meta-rule that made this smooth: **prove each layer manually, then via
`workflow_dispatch`, and only then enable the cron.** Concretely:

1. **Schema + validation first.** Card schema, `validate` script, PR gate.
   Write 2–3 real cards by hand.
2. **Audio pipeline.** TTS one card locally; check `timing.json` word
   boundaries; build the caching + retry scaffolding immediately (the flaky-TTS
   defenses are cheaper to build than to retrofit).
3. **Render pipeline.** Remotion comps against the timing file; `pnpm still`
   for fast visual iteration; remember `bundle()` needs explicit `publicDir`.
   Render one card end-to-end locally.
4. **CI build.** The release workflow with a matrix, `fail-fast: false`,
   Chrome cache. Trigger via `workflow_dispatch` on one card before enabling
   the push trigger.
5. **Publish tool** (separate repo). CLI with typed errors, env-var config,
   tests with mocked HTTP. Post once **manually** to the real platform —
   this catches spec/permission surprises (aspect ratio, token scopes, App
   Review gates) before any automation exists.
6. **The drip queue.** State branch + Contents API write-back; run via
   `workflow_dispatch` until a full green run updates state correctly; only
   then uncomment `schedule:`. Remember the three `GITHUB_TOKEN` identity
   traps (PRs don't trigger checks, issues author as bot, protected branches
   reject the bot).
7. **Watchdog + docs.** Freshness alert, runbook page, and write lessons into
   code comments where the trap lives (the `scanHoldIndex` pattern) — a wiki
   page can be ignored; a comment at the trap site can't.

## Pre-flight checklist for a clone (new domain or platform)

- [ ] Card schema adapted; id⇔filename rule kept; fixture card excluded by `_` prefix
- [ ] TTS voice chosen **and** timestamp source confirmed (engine-native or whisper alignment)
- [ ] Fonts for the target language bundled in-repo
- [ ] Platform's API post limit looked up (FB Reels 30/24h *moving*; IG 100/24h; check yours) and cadence set well under it
- [ ] Publishing scopes/permissions verified with **one manual post** before automating
- [ ] State branch created and seeded with any already-posted items
- [ ] All `gh` calls carry `-R "$GITHUB_REPOSITORY"` (no-checkout jobs)
- [ ] Cron minute ≠ `:00`; job idempotent under double-fire
- [ ] Tool repo reachable by the consumer repo's runner (public, or PAT in the git URL)
- [ ] Freshness watchdog wired to something you actually read

## What "smooth" looks like

The rebuilt pipeline is smooth when every failure is **boring**: a TTS hiccup
retries itself; a dead cron tick is absorbed by the next one; a failed publish
leaves the queue untouched; a bad card fails validation at the PR, not at
render; and any published artifact can be regenerated bit-for-bit from its
config snapshot. None of that requires cleverness — just the ordering
discipline above.
