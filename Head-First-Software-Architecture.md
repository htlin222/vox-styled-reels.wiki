# Head First Software Architecture, applied to this repo

*Head First Software Architecture* (Raju Gandhi, Mark Richards, Neal Ford;
O'Reilly, 2024) is an entry-level book that tries to answer one deceptively
simple question: **what is architecture, as opposed to design, and how do you
reason about it on purpose?** It resists the urge to hand you a catalogue of
frameworks. Instead it gives you a small, durable skeleton for thinking:
**four dimensions** every architecture is made of, and **two laws** that hold
whatever you build.

This page teaches that skeleton and maps each piece onto `vox-styled-reels`.
The promise: even if you never read the book, by the end you'll understand
*why this project looks the way it does* — why GitHub Releases are the database,
why the render is seeded, why Facebook lives in a separate CLI. Nothing here is
generic; every concept lands on a real file, workflow, or decision.

The skeleton, in one breath:

- **Four dimensions** — architectural characteristics (the *-ilities*), logical
  components, architectural style, and architectural decisions.
- **Two laws** — (1) *everything is a trade-off*; (2) *why is more important
  than how*.

---

## Architecture vs. design: "how much does it hurt to change?"

The book's sharpest tool is a single test. A decision is **architectural** if
reversing it is expensive and ripples across the system; it's **design** if you
can change it cheaply and locally. Architecture is the set of decisions you'd
hate to undo. Design is everything you can refactor on a quiet afternoon.

- **Architecture-level (hurts):** *state and the message bus both live in git —
  issues, PRs, releases, and the `fb-state` branch.* Ripping this out means
  redesigning every workflow, the idempotency model, and the audit trail at
  once. It is the load-bearing wall.
- **Design-level (cheap):** *how a karaoke word decides when to un-highlight*
  (`scanHoldIndex` holding until the next word's `startMs`). It's a real,
  documented decision with a comment guarding it — but it's one function. Swap
  the rule and nothing outside the effect notices.

Keep this test in mind: everything below is really about spending your scarce
"expensive to change" budget on the right things.

---

## The four dimensions

### a) Architectural characteristics (the *-ilities*)

Characteristics are the *non-functional* success criteria — the qualities the
system must have regardless of what features it grows. Scalability,
reliability, testability, security, and so on. The craft is **not** collecting
all of them; it's naming the two or three **driving** characteristics that
actually shape structure, and consciously *declining* the rest so they don't
quietly inflate your cost.

`vox-styled-reels` is driven by four, and you can point at where each one lives:

| Driving characteristic | Where it shows up in this repo |
| --- | --- |
| **Reproducibility / determinism** | Seeded randomness; TTS timings snapshotted into `out/<id>/config.json` so a published video reproduces bit-for-bit even though Edge-TTS is non-deterministic run-to-run. |
| **Durability / recoverability** | Every stage (issue → PR → release) is a durable artifact and independently re-runnable; a failure at any stage strands no work. State survives on the `fb-state` branch, not in RAM. |
| **Decoupling / evolvability** | Distribution is a clean seam: this repo owns *what/when*, `fb-cli` owns *how* to talk to Facebook. Either side can change without the other. |
| **Auditability** | Because git is the substrate, every card, draft, render, and post is a commit/PR/release you can inspect after the fact. The trail is free. |

**Deliberately *not* pursued** — and that's the point:

- **Low latency / throughput.** The queue drips *one Reel per hour* on purpose
  (the cron cadence *is* the rate limiter). A backlog draining slowly is a
  feature, not a bug to engineer away.
- **High availability.** GitHub cron is best-effort — measured firing ~every
  3.5 h, not hourly. The design absorbs that instead of fighting it.
- **Horizontal scale.** One Page, a personal publishing cadence. Nothing here
  is built to serve concurrent tenants or spikes.

### b) Logical components (cohesion and coupling)

A **logical component** is a unit of the system with a clear responsibility and
a boundary. Good components are **highly cohesive** (one job, done in one place)
and **loosely coupled** (they talk through narrow, stable seams rather than
reaching into each other's internals). Getting the boundaries right is most of
architecture; the styles and diagrams are downstream of it.

The real components here, and why the lines fall where they do:

| Component | Responsibility | Boundary rationale |
| --- | --- | --- |
| **Authoring** (`deck.md` → issues `label:card` → `cards/<id>.json`) | Turn human intent into a validated card | An LLM drafts, but the card only enters the system through a **zod-gated PR** — *lenient in, strict out*. The schema is the boundary. |
| **Production** (`scripts/generate-audio.ts`, Remotion `render.ts`) | Card JSON → audio + video artifacts | Pure, seeded, testable in isolation; renders are the real integration test. Knows nothing about Facebook. |
| **Distribution** (`post-reel-queue.yml` + `fb-cli`) | Pick the next unposted release, post it | Talks to the outside world through *one command line and a few env vars*. The domain repo never learns the Facebook API. |
| **State** (`fb-state` branch, Contents API) | Remember what's been posted | Isolated on an unprotected branch so workflow state churn never touches `main`, and the bot never fights a protected branch. |

The seam between **Production** and **Distribution** is the one to notice: it's
what lets `fb-cli` be a generic, reusable, *public* tool while all the vox
domain logic stays home.

### c) Architectural style

The book splits styles into two families. **Monolithic** styles deploy as one
unit (layered, modular monolith, pipeline). **Distributed** styles are many
independently deployed services communicating over a network (microservices,
event-driven, space-based) — more scalable and evolvable, but paying in
complexity, latency, and debugging pain.

This project's style is an **event-driven pipeline where GitHub itself is both
the message bus and the durable state store.** Issues, PRs, releases, and branch
writes are the events; the release artifacts and the `fb-state` file are the
store. Workflows are the stateless handlers that fire on those events.

Crucially, this style was **forced by the driving characteristics**, not chosen
for fashion:

- *Durability + auditability* demand that every message also be a persisted,
  inspectable artifact — so the bus and the store collapse into one thing:
  git. A conventional in-memory queue would satisfy neither.
- *Decoupling* demands event boundaries rather than in-process calls, so each
  stage can be re-run alone.
- *Reproducibility* demands that a handler be a pure function of a durable
  input (the card JSON + snapshotted timings), which is exactly what an
  artifact-driven pipeline gives you.

Pick those characteristics and you back into this style almost inevitably.

### d) Architectural decisions (ADRs)

An **Architecture Decision Record** captures a choice in three parts:
**Context** (the forces in play), **Decision** (what you chose), and
**Consequences** (what you gained *and* what you gave up — honestly, both signs).
The value isn't ceremony; it's forcing yourself to write down the minus, so a
future maintainer doesn't "fix" a deliberate trade-off.

Three real decisions from this repo, in ADR shape:

| Decision | Context | Consequence (+) | Consequence (−) |
| --- | --- | --- | --- |
| **Git + Releases as state store and message bus** | Need durable, auditable, re-runnable stages with no server to operate | Free infra, every step inspectable, idempotent by construction | Slower than a real queue; wholly GitHub-bound; cron is best-effort |
| **Workflow state on unprotected `fb-state`, via Contents API** | Bot's `GITHUB_TOKEN` cannot push to a protected `main` (GH006) | Write-back always succeeds; `main` history stays clean | A second branch to understand; state isn't in the obvious place |
| **Distribution via a separate public `fb-cli`** | Facebook's Reels flow is fiddly (3-phase upload); want it reusable and testable | Clean seam, tool reusable elsewhere, least-privilege token in CI | An extra moving part to keep in sync; the tool must stay reachable |

Several of these ADRs are *already written into the code and the
[Lessons Learned](Lessons-Learned) page* — the "record success after the side
effect" ordering, for instance, is an ADR enforced by step order.

---

## The two laws

### First law: everything is a trade-off

The book's flat assertion is that **there are no right answers in architecture,
only trade-offs** — if something looks like a pure win, you haven't found the
cost yet. The discipline is to state the cost out loud. Here's the ledger for
the three biggest bets:

| Bet | What we bought | What we paid |
| --- | --- | --- |
| Git + Releases as bus & store | Auditable, re-runnable, zero-infra, free | Latency; coupling to GitHub; best-effort cron |
| Deterministic, seeded render | Bit-for-bit reproducibility; a bug is always reproducible | Less spontaneity; timings must be snapshotted and carried |
| Decoupled `fb-cli` distribution | A clean, reusable seam; least-privilege CI | One more component to keep in lockstep |

Notice there is no row without a right-hand column. That's the law working.

### Second law: why is more important than how

The book's second law is that **understanding *why* a decision was made matters
more than the mechanics of *how* it works** — the *how* is recoverable from the
code, but the *why* evaporates unless you capture it, and losing it is how teams
"refactor" a deliberate constraint into a regression.

This project takes the second law almost literally: the *why* is stored next to,
or inside, the thing it governs.

- **In the code:** `scanHoldIndex` carries a comment *forbidding* the obvious
  "fix," because the flicker it prevents isn't visible in a unit test.
- **In the wiki:** [Lessons Learned](Lessons-Learned) is a catalogue of *whys* —
  why `-R "$GITHUB_REPOSITORY"` is on every `gh` call, why `fb-cli` went public,
  why success is recorded only after the post.
- **In the workflows:** cron is `:17` not `:00`, and the queue is state-driven
  not time-driven — decisions meaningless without their rationale.

---

## The one lesson to take away

If you remember a single thing: **spend your "expensive to change" budget
deliberately, and write down the trade-off you made.** This project put its
architectural budget into *durability, reproducibility, and decoupling* — and
paid for it in *speed and GitHub lock-in*, on purpose, in writing. Everything
else — an effect's timing rule, a texture, a caption format — was kept cheap to
change so it never had to be an architectural decision at all.

---

## Further reading

- [Reels → Facebook Pipeline](Reels-to-Facebook-Pipeline) — the event-driven
  pipeline in full, stage by stage.
- [Pattern: git-installed CLI as CI/CD](CLI-as-CI-CD-Pattern) — the
  Production/Distribution seam as a reusable recipe.
- [Lessons Learned](Lessons-Learned) — the *whys*, the second law in practice.
- [Content Production Design](Content-Production-Design) — where design-level
  (cheap-to-change) decisions live.
- [Starting Over: the Blueprint](Starting-Over) — the same architecture, viewed
  as something you'd rebuild for a new domain.
- *Head First Software Architecture*, Gandhi, Richards & Ford (O'Reilly, 2024) —
  the source of the four-dimensions / two-laws skeleton.
