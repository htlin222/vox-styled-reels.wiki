# Lessons Learned

The non-obvious things that cost real debugging time while building the
[Reels → Facebook Pipeline](Reels-to-Facebook-Pipeline). Each is a reusable
principle, not just a vox quirk.

---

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

### Meta-lesson: prove it, then automate it

We verified each layer before trusting it: posted one reel **manually**, then ran
the workflow via **`workflow_dispatch` with `schedule` disabled**, and only
turned on the hourly cron once a full run was green and the state file updated
correctly. Cheap manual checks caught #2, #3, and #4 before they could run
unattended for hours.
