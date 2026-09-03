# Working with coding agents

A short guide to what's worked for us, plus three skills we use daily as working examples. Take
what's useful, ignore the rest.

## Best practices

**Make the agent read before it asks.** An agent that greps the codebase first asks two sharp
questions. One that asks first asks eight useless ones.

**Say what you're *not* building.** Agents expand scope by default. Non-goals are worth more than
another paragraph of requirements.

**Gate the irreversible things, not the reversible ones.** Approving every file edit trains you to
click through. Approving the PR — once, with a clear summary — is a review you'll actually do.

**Ask for plain-words reports.** One line per changed file: what changed, why, what you gain. If
the agent can't explain a file that way, that's the file to look at.

**Make it fail loud.** "Done" is wrong if a step was skipped. "Tests pass" is wrong if any were
skipped. Ask for the gap, not a rounded-off summary.

**Cap anything that loops.** An agent retrying a fix it can't make is worse than an open comment.
Give it a stopping condition and a handoff back to a human.

**Keep project context short.** A `CLAUDE.md` is loaded on every turn, so put only what an agent
would otherwise get wrong — a non-obvious constraint, a silent failure mode. Not a style guide,
and nothing re-derivable from the code.

## The three skills

- **`/dev`** — builds a feature with you in the loop at three points: the requirements, the
  design, and the PR. For work that's new or loosely specified.
- **`/code-review`** — reviews a pull request or your local branch with three reviewers looking at
  different things, and reports only what's worth your attention.
- **`/babysit`** — picks up review comments on a PR, fixes the safe ones, asks you about the rest.

They're prompts, not code. Read them, edit anything you disagree with, and commit them to your
repo like any other file.

## Using them

Copy the folders into your repo:

```
your-repo/.claude/skills/
  dev/SKILL.md
  code-review/SKILL.md
  babysit/SKILL.md
```

They look up your commands in a `CLAUDE.md` at your repo root, so add one:

```markdown
# <project>

## Commands
- Lint: `npm run lint`
- Test: `npm test`
- Typecheck: `npm run typecheck`
- Run locally: `npm run dev`
```

Then, in Claude Code:

```
/dev add rate limiting to the webhook endpoint
/code-review --local
/babysit
```
