# Pattern: git-installed CLI as CI/CD

How this repo runs an **external CLI tool** ([`fb-cli`](https://github.com/htlin222/fb-cli))
from GitHub Actions to publish content — without publishing the tool to PyPI,
without vendoring its code, and without a server. The same recipe applies to any
`uv`/`pipx`-installable CLI you own.

The idea: **the tool repo owns *how*; the content repo owns *when and what*.**
`vox-styled-reels` decides which release to post and when; `fb-cli` knows the
Facebook API. They integrate through one command line and a couple of env vars.

---

## The building blocks

### 1. Install the tool straight from git (no PyPI)

```sh
uvx --from git+https://github.com/htlin222/fb-cli fb-cli post-reel short.mp4 "caption"
```

`uvx` clones, builds, and runs the console script in one shot.

- The `--from git+…` target is the **repo**; the trailing `fb-cli` is the
  **console-script name** (from the tool's `[project.scripts]`).
- Pin a ref for reproducibility: `git+https://github.com/htlin222/fb-cli@v1.2.0`
  (tag/branch/SHA). No ref = default branch.
- **The tool repo must be reachable by the runner.** A public repo clones
  anonymously. A private one needs a PAT in the URL
  (`git+https://x-access-token:${PAT}@github.com/owner/repo`) — the calling
  repo's `GITHUB_TOKEN` only grants access to *itself*, not to other repos.

### 2. Configure via secrets → env vars

The tool reads plain env vars (`fb-cli` picks up any `FB_*`), so CI wiring is
just: **repo secret → step `env:` → tool**. No config files in the runner.

```yaml
env:
  FB_PAGE_ID:           ${{ secrets.FB_PAGE_ID }}
  FB_PAGE_ACCESS_TOKEN: ${{ secrets.FB_PAGE_ACCESS_TOKEN }}
```

Set them once: `gh secret set FB_PAGE_ID -R owner/repo` (pipe the value in;
never echo it).

### 3. Keep durable state on an unprotected branch

Anything the workflow must remember across runs (here: which cards were already
posted) lives in a file on a dedicated **unprotected** branch (`fb-state`),
read/written via the Contents API — *not* committed back to a protected `main`.
See [Lessons Learned #1](Lessons-Learned).

---

## The practices we follow (for vox)

These are the conventions that make the automation safe to leave running
unattended:

- **Idempotent, state-driven queue.** Never "post on release". Instead: list all
  candidates, subtract a persisted *done* set, act on the remainder. A re-run,
  a re-render, or a missed hour can't cause a double-post.
- **Record success *after* the side effect, never before.** Publish → then mark
  done. If publish fails, the job fails and nothing is recorded, so the item is
  retried next tick. (Ordering the steps this way is the whole safety net.)
- **Rate-limit-aware drip.** Respect the downstream API's ceiling by design:
  Reels allow 30 posts / 24 h, so we post **one per hour** (≤24/day) rather than
  bursting a backlog. The cron cadence *is* the rate limiter.
- **Decouple tool from content.** The tool is generic and reusable; the content
  repo holds all the domain logic (which asset, how to build the caption). The
  tool never learns about vox.
- **Least privilege in CI.** Only the Page token reaches CI — not the OAuth
  flow, user token, or app secret. `permissions:` is scoped to what the job
  needs (`contents: write` for the state file).
- **Verify before automating.** We proved the path manually (one real reel),
  then ran the workflow via `workflow_dispatch` with the `schedule` disabled,
  and only re-enabled the cron once the end-to-end run was green.

---

## Template workflow

A minimal, reusable shape for "drip items from a queue through a git-installed
CLI, one per tick." Adapt the `pick`/`act` steps to your tool.

```yaml
name: Drip queue via CLI
on:
  schedule: [{ cron: "17 * * * *" }]
  workflow_dispatch: {}
concurrency: { group: drip-queue, cancel-in-progress: false }
permissions: { contents: write }
env:
  STATE_BRANCH: automation-state
  STATE_FILE: done.txt

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: astral-sh/setup-uv@v5   # provides uvx

      - name: Pick next undone item
        id: pick
        env: { GH_TOKEN: ${{ github.token }} }
        run: |
          gh api "repos/$GITHUB_REPOSITORY/contents/$STATE_FILE?ref=$STATE_BRANCH" \
            --jq '.content' 2>/dev/null | base64 --decode > done.txt || : > done.txt
          # NOTE: no checkout ⇒ every `gh release/…` call needs -R "$GITHUB_REPOSITORY"
          mapfile -t all < <(gh release list -R "$GITHUB_REPOSITORY" -L 500 \
            --json tagName,createdAt -q 'sort_by(.createdAt) | .[].tagName')
          next=""; for t in "${all[@]}"; do grep -qxF "$t" done.txt || { next="$t"; break; }; done
          echo "item=$next" >> "$GITHUB_OUTPUT"

      - name: Act
        if: steps.pick.outputs.item != ''
        env:
          GH_TOKEN: ${{ github.token }}
          ITEM: ${{ steps.pick.outputs.item }}
          FB_PAGE_ID:           ${{ secrets.FB_PAGE_ID }}
          FB_PAGE_ACCESS_TOKEN: ${{ secrets.FB_PAGE_ACCESS_TOKEN }}
        run: |
          gh release download "$ITEM" -R "$GITHUB_REPOSITORY" -p short.mp4 --clobber
          uvx --from git+https://github.com/htlin222/fb-cli fb-cli post-reel short.mp4 "…"

      - name: Mark done (only if Act succeeded)
        if: steps.pick.outputs.item != ''
        env: { GH_TOKEN: ${{ github.token }}, ITEM: ${{ steps.pick.outputs.item }} }
        run: |
          echo "$ITEM" >> done.txt
          sha=$(gh api "repos/$GITHUB_REPOSITORY/contents/$STATE_FILE?ref=$STATE_BRANCH" --jq .sha 2>/dev/null || true)
          gh api --method PUT "repos/$GITHUB_REPOSITORY/contents/$STATE_FILE" \
            -f message="done: $ITEM [skip ci]" -f content="$(base64 -w0 < done.txt)" \
            -f branch="$STATE_BRANCH" ${sha:+-f sha="$sha"}
```

---

## Adoption checklist

- [ ] Tool repo is reachable by the runner (public, or a PAT in the git URL)
- [ ] Tool exposes a stable console script; pin a ref if you need reproducibility
- [ ] Secrets set on the **content** repo (`gh secret set …`)
- [ ] Job `permissions:` scoped to the minimum (`contents: write` for state)
- [ ] State on an **unprotected** branch, written via Contents API
- [ ] `gh release/api` calls pass `-R "$GITHUB_REPOSITORY"` (no checkout)
- [ ] Success recorded **after** the side effect
- [ ] Cadence respects the downstream rate limit
- [ ] Proven manually, then via `workflow_dispatch`, before enabling `schedule`
