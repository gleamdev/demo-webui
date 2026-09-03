---
name: code-review
description: Review a pull request or the current branch's local changes with three parallel reviewers. Reports only findings worth a senior engineer's attention.
allowed-tools: Bash, Read, Grep, Glob, Agent
---

# /code-review

Three reviewers look at different things, then you report only what's worth someone's attention.

**Input**: $ARGUMENTS — empty or `--local` reviews this branch and prints the report; a PR number
or URL reviews that PR and posts the findings on GitHub.

Local mode is also how `/ship` reviews a branch **before** the PR exists: a sub-agent runs this
skill and its report is the output. In that case you'll have been given the ticket the change is
meant to implement and nothing about how it was built — deliberately. Judge the diff against the
ticket, not against anyone's account of their own work.

Don't build, lint, or run tests — CI does that.

---

## 1. Get the diff

**Local:**

```bash
git fetch origin main --quiet 2>/dev/null || true
MERGE_BASE=$(git merge-base origin/main HEAD)
git diff ${MERGE_BASE} > /tmp/review.diff
git diff ${MERGE_BASE} --name-only          # the file list
git log ${MERGE_BASE}..HEAD --oneline       # the change description
```

Empty diff or empty file list → say so and stop.

Anchor on the merge base, not `origin/main` — on a stale branch, diffing against `origin/main`
also carries the *reverse* of everything that landed upstream, so someone else's work reads as
deletions the author made. Note `git diff <commit>` with no second operand includes uncommitted
changes; the three-dot form would drop them.

**PR:**

```bash
gh pr view ${PR} --json state,isDraft,author,title,body,files,headRefOid
gh repo view --json nameWithOwner -q '.nameWithOwner'   # save as REPO
gh pr diff ${PR} > /tmp/review.diff
```

Skip and say why if it's closed, merged, a draft, or from a bot. Save `headRefOid` as the commit
SHA for the review payload.

Either way, read the root `CLAUDE.md` plus the `CLAUDE.md` of every directory the diff touches —
those are the rules you're reviewing against.

## 2. Run three reviewers in parallel

Launch all three as Agent calls **in a single message** — sequentially is three times the wall
clock for the same result. Each gets the diff, the change description, and the `CLAUDE.md`
contents, and returns findings as `{ file, line, severity, category, description, details }`.

`severity` is 0-100 combining confidence *and* impact — **report only 75 and up.** High confidence
in a low-impact nitpick is not a finding.

**A — conventions and security.** Violations of the rules in those `CLAUDE.md` files, quoting the
specific rule. Missing auth checks, injection, hardcoded secrets, untrusted input crossing a trust
boundary without validation.

**B — correctness.** Logic errors, null handling, race conditions, off-by-one. Errors silently
swallowed — an empty catch, or catch-and-log on a path the caller must know failed. **Invented
interfaces**: APIs, fields or library methods that don't exist here or in the dependencies — a
signature failure of generated code, so grep the symbol before reporting. **Backwards
compatibility**: response shapes, stored formats, CLI flags that existing clients depend on.

**C — coherence and structure.** Does the code do what the ticket or PR description claims — all
of it, and nothing beyond it? Anything unrelated
mixed in? Does it duplicate an existing utility? A function that took on a second responsibility,
comments narrating *what* the code does, dead code added in the diff.

**Line counts are not findings** — not for functions, not for files. Name the concrete harm the
diff introduced and propose a fix that's in scope; if it needs a larger refactor, don't report it.

## 3. What is not a finding

Score these 0. Any of them, reported often enough, gets the whole review muted.

- Pre-existing issues on lines the diff didn't touch.
- File or function size with no concrete harm demonstrated.
- Anything the linter, typechecker or compiler already catches.
- **Missing tests or coverage gaps — unconditionally.** Coverage is an authoring decision, not a
  review one. A reviewer that raises it every time stops being read.
- Naming taste, documentation opinions, nitpicks a senior engineer wouldn't raise.
- Deliberate changes that match the stated purpose of the ticket or PR.

## 4. Report

Keep findings ≥ 75, deduplicate (same file and line → highest severity wins). Status:
`NEEDS ATTENTION` if anything is ≥ 85, `ADVISORY` if all are 75-84, `LOOKS GOOD` if none.

**Local** — print, write no files:

```
## Code review — <N> finding(s)

### [90 | SECURITY] src/thing.ts:48
<one-line description>
<the evidence, the rule if there is one, and the suggested fix>

Status: NEEDS ATTENTION
```

**PR** — post one review with inline comments:

Write the payload to `/tmp/payload.json`:

```json
{
  "commit_id": "<headRefOid>",
  "body": "## Code review\n\n<summary and status>",
  "event": "REQUEST_CHANGES",
  "comments": [
    { "path": "src/thing.ts", "line": 48, "side": "RIGHT",
      "body": "**[SECURITY | 90]** <description>\n\n<details>" }
  ]
}
```

```bash
gh api repos/${REPO}/pulls/${PR}/reviews --method POST --input /tmp/payload.json
```

`event`: `REQUEST_CHANGES` if anything is ≥ 85, `COMMENT` if all are 75-84, `APPROVE` if none. The
API rejects a comment on a line outside the diff's changed hunks — move that finding into the
review body rather than dropping it.
