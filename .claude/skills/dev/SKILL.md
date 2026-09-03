---
name: dev
description: Build a feature with a human in the loop at three points - requirements, design, and PR. Use when the task is new or loosely specified.
allowed-tools: Bash, Read, Write, Edit, Grep, Glob, AskUserQuestion
---

# /dev — build a feature, with three checkpoints

Work on your own, and stop at exactly three points: the **spec**, the **design**, and the **PR**.

**Input**: $ARGUMENTS · Read the root `CLAUDE.md` first for this project's commands.

---

## 1. Read the code before you ask anything

Grep and read the code the task names — routes, tables, services, screens. Note what already
exists that you could reuse.

Then post a short note: what you verified and where, and the real unknowns the code can't answer.
Only those become questions.

## 2. Grill the requirements

Restate the task in one paragraph, then ask via `AskUserQuestion`:

- **If the repo can answer it, the repo answers it.** Never ask what a grep would tell you.
- Max 4 questions a round, and **every question carries your recommended answer first**, marked
  "(Recommended)", with a one-line tradeoff.
- Skip anything whose answer wouldn't change what you build.

Go after the risky unknowns: what's explicitly **not** included, the error and empty states, how
it fails, what existing data must keep working, anything touching auth or secrets. Replace
"fast" and "simple" with a number or an observable behavior.

Stop after 1-3 rounds — a grill that annoys the user into "just build it" has failed. Then:

```
## Spec: [title]
**Goal**: [1-2 sentences]   **Non-goals**: [what we're not building]
**Acceptance criteria** (each testable): 1. ...
**Decisions**: [question] → [answer]
**Assumptions I'm making without asking**: ...
```

**CHECKPOINT 1** — confirm in plain conversation, not `AskUserQuestion`: the useful reply here is
often an edited spec, not a picked option.

## 3. Design the simplest thing that meets the spec

Branch (`git checkout -b <slug>`), then work it out by reading code, not writing it. The bar is
the simplest thing that satisfies the spec, not the most extensible — if you're adding a layer,
name the failure it prevents. If you can't, drop it. Present it in plain words:

```
## Proposed design
**Approach**: [3-6 sentences, no jargon — what gets built, how it fits what's there]
**What we touch**: `path` — [what changes] · [why]
**Deliberately not building**: [what a fancier design would add, and why we don't need it]
**Risks**: [honest list, or "low — <why>"]
```

A breaking change, a migration or a security implication goes here as an explicit decision, not a
footnote.

**CHECKPOINT 2** — approve / adjust / abort. After two rejected designs, stop drafting and talk it
through.

## 4. Build it

Match the surrounding code — its naming, its idioms, its comment density.

- Touch only what you must. Don't improve adjacent code or formatting.
- Don't copy-paste-and-tweak; parameterize instead.
- Default to no comments. Write one only for a non-obvious **why**, never the what.
- Tests should encode *why* the behavior matters. A test that can't fail when the rule changes
  isn't a test.

## 5. Verify

Run the project's lint and test commands, then actually exercise the feature — 2-5 happy paths
through the real app, not just the suite. Report each as PASS/FAIL with what you observed.

After 3 rounds of failure, stop and ask. **Never report a step as passed that you didn't run** —
if you couldn't run it, say so and why.

Then commit — `<type>(<scope>): <description>` with a line on *why*, staging specific files and
never `git add -A` — run `/code-review --local`, fix what it finds, and check each acceptance
criterion off the spec.

## 6. Report, then ask before pushing

This is what the user reads *instead of* the diff.

```
## Ready to ship: [title]
**What changed, file by file**: `path` — [what changed] · [why] · [what we gain]
(one line per file, plain words, every changed file listed)
**Acceptance criteria**: [criterion / status / evidence]
**Verification**: lint [result] · tests [N passed] · manual [scenarios + results]
**Worth a second look**: [auth paths touched, new input parsing — or "nothing"]
**Not done / follow-ups**: [anything skipped or deferred, stated loudly — or "nothing"]
```

**CHECKPOINT 3** — push & open PR / adjust / abort. **Never push without approval here**, however
smoothly the earlier checkpoints went. On adjust, re-run verify before re-presenting — never show
a report whose test results predate the latest edit.

On approval, put the file-by-file section in the PR body and print the URL:

```bash
git push -u origin $(git branch --show-current)
gh pr create --title "<commit subject>" --body-file -
```
