---
name: babysit
description: Pick up unresolved review findings on a PR, fix the safe ones, escalate anything that needs a human decision. Built to run on a loop.
allowed-tools: Bash, Read, Edit, Grep, Glob
---

# /babysit — clear the review findings on a PR

Take the open review threads on a PR, fix what's safely fixable, ask about what isn't, and resolve
the threads you handled. Built to run on a loop: `/loop 5m /babysit`.

**Input**: $ARGUMENTS — optionally a PR number; otherwise the current branch's PR.

---

## 1. Find the PR, then check the cycle cap

```bash
gh pr view --json number,headRefName,baseRefName
gh repo view --json owner,name --jq '{owner: .owner.login, name: .name}'
```

No PR for this branch → say so and stop. Save the PR number, the base branch as `BASE_REF`, and
the owner and repo for the API calls below.

Count previous babysit commits **on this branch only** — not the whole history, or a branch cut
from a long-lived `main` trips the cap on cycle one:

```bash
BASE_SHA=$(git merge-base "origin/$BASE_REF" HEAD)
git log "$BASE_SHA..HEAD" --oneline | grep -c 'address review findings' || true
```

**At 3 or more, stop**: "cycle limit reached — the rest needs a human." Three rounds that didn't
close it means these aren't the mechanical kind of finding, and a fourth won't discover that.

## 2. Fetch the unresolved threads

```bash
gh api graphql -f query='query {
  repository(owner: "<OWNER>", name: "<REPO>") {
    pullRequest(number: <PR>) {
      reviewThreads(first: 50) { nodes { id isResolved
        comments(first: 100) { nodes { databaseId body path line originalLine } } } }
    }
  }
}'
```

Keep the unresolved ones, saving each thread's `id` and its **first comment's `databaseId`** — the
numeric one, needed to reply.

Skip any thread whose replies already say "handled by babysit" or "reverted by babysit" — you did
that in an earlier cycle, and re-litigating it is how a loop spins.

Nothing unresolved? Check whether the review has seen the latest code:

```bash
gh api repos/<OWNER>/<REPO>/pulls/<PR>/reviews --jq '.[-1].commit_id'
gh pr view <PR> --json headRefOid --jq '.headRefOid'
```

Same → "nothing to do." Different → "review hasn't run on the latest commit yet." Stop either way.

## 3. Sort each finding

Read the first comment in the thread, then pick exactly one bucket.

**FIX** — safe without asking. *All* must hold: there's a clear fix or the problem is obvious;
it's 1-3 files; it doesn't change the PR's scope; and it's the mechanical kind — a typo, a wording
mismatch, a missing guard, formatting, a wrong cross-reference or variable name.

**DISMISS** — not real. It points at code that's no longer there, it's factually wrong (verify by
reading the code — don't take the claim's word for it), or a later commit already fixed it.

**ASK** — needs a human. It changes scope or adds real behavior, it's a design trade-off, it's
high severity with a non-trivial fix, it's ambiguous, or it would touch many files.

**When you're between FIX and ASK, it's ASK.** Asking costs one message; a wrong autonomous fix
costs someone an afternoon unpicking a confusing commit.

Show the sorting as a table — file:line, severity, action, why — before acting.

## 4. Escalate the ASKs first

**If there are any ASK findings, stop here — before applying a single fix.** Present each with
what it says, why it needs them, and the options: fix it (say what you'd do) · dismiss it · skip
for now. Re-present anything unanswered next cycle; skipped threads stay open and you don't ask
again.

## 5. Fix, verify, push

Run the project's lint and test commands **before** touching anything, so you know which failures
were already there. Make the fixes, re-run, and revert only those that caused **new** failures —
pre-existing ones aren't yours.

Stage only the files whose fixes survived, never `git add -A`, then
`git commit -m "fix(<scope>): address review findings" && git push`.

## 6. Close the threads

```bash
gh api repos/<OWNER>/<REPO>/pulls/<PR>/comments/<DATABASE_ID>/replies -f body="<message>"
gh api graphql -f query='mutation {
  resolveReviewThread(input: {threadId: "<THREAD_ID>"}) { thread { isResolved } }
}'
```

Reply to the **first** comment in each thread — the finding itself, not a later reply.

- **Fixed** — reply with what you changed, then resolve.
- **Dismissed** — reply with why it isn't real, then resolve.
- **Reverted** — reply "reverted by babysit — it broke `<test>`, needs a manual fix." Don't resolve.
- **Skipped** — reply "skipped by babysit — deferred by the author." Don't resolve.

Only resolve a thread you actually handled: a resolved thread claims the finding is dealt with,
and it's the one signal a human trusts without re-reading the code.

Finish with a one-line summary: PR, and how many were fixed / reverted / dismissed / skipped.
