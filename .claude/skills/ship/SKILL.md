---
name: ship
description: Take a Jira ticket and drive it to a pull request autonomously - plan, branch, implement, verify, then an internal code review by a sub-agent before the PR is created.
allowed-tools: Bash, Read, Write, Edit, Grep, Glob, Agent, Skill
---

# /ship — Jira ticket to pull request

Autonomous: no approval gates. You stop only when the ticket is genuinely ambiguous, the plan is
high-risk, or a circuit breaker trips.

**The rule that shapes this skill: the code review happens *before* the PR exists**, and it's done
by a **sub-agent with its own context** — not by you. You wrote the code; you're the worst
reviewer of it. A fresh agent that only sees the diff and the ticket catches what you rationalized.

**Input**: $ARGUMENTS — a Jira issue key (e.g. `ABC-123`), or a description.

Read the root `CLAUDE.md` first for this project's commands and conventions.

---

## 1. Read the ticket

If `$ARGUMENTS` looks like an issue key, fetch it. Use your Atlassian MCP tools if they're
connected; otherwise the REST API:

```bash
curl -s -u "$JIRA_EMAIL:$JIRA_TOKEN" \
  "$JIRA_BASE/rest/api/3/issue/${KEY}?fields=summary,description,issuetype,priority,labels"
```

Keep the summary, description, acceptance criteria, type and labels as the **ticket context**. If
`$ARGUMENTS` is plain text, that text is the ticket context and there's no Jira to update later.

**Then check it's actually actionable.** Stop and ask if any of these hold:

- no clear "done when" — nothing testable to build against
- vague scope: "improve performance", "fix the bug", with no specifics
- two or more readings that would produce very different implementations
- it references a system, decision or convention you can't find

An autonomous pipeline that guesses at an ambiguous ticket produces a confident PR that solves the
wrong problem. That costs far more than asking. When you stop, say exactly what's unclear and what
you need.

## 2. Branch and plan

```bash
git checkout -b ${KEY,,}-<2-3 word slug>     # e.g. abc-123-webhook-retries
```

Move the ticket to In Progress:

```bash
curl -s -u "$JIRA_EMAIL:$JIRA_TOKEN" -X POST -H 'Content-Type: application/json' \
  "$JIRA_BASE/rest/api/3/issue/${KEY}/transitions" -d '{"transition":{"id":"<id>"}}'
```

Then read the code the ticket touches — routes, tables, services, screens — and note what already
exists that you could reuse. Write a short plan: the approach, the files you'll change and why,
and the risks. Keep it in your head or in `/tmp`; **never commit it**.

The bar is the simplest thing that satisfies the ticket, not the most extensible. If you're adding
a layer, name the failure it prevents; if you can't, drop it.

**Stop and confirm before implementing** if the plan involves a breaking API change, a data
migration, a change to auth or permissions, or a security trade-off. This is the one safety valve
in an otherwise unattended run: an autonomous pipeline shouldn't implement its own high-risk plan
without a human saying yes.

## 3. Implement

Match the surrounding code — its naming, its idioms, its comment density.

- Touch only what you must. Don't improve adjacent code or formatting.
- Don't copy-paste-and-tweak; parameterize instead.
- Default to no comments. Write one only for a non-obvious **why**, never the what.
- Tests should encode *why* the behavior matters. A test that can't fail when the rule changes
  isn't a test.

## 4. Verify

Run the project's lint and test commands, then exercise the change — 2-5 happy paths through the
real app, not just the suite.

Fix and re-run on failure. **After 3 rounds, stop and report** — you're not converging and the 4th
attempt won't either. **Never report a step as passed that you didn't run**; if you couldn't run
it, say so and why.

Then commit — `<type>(<scope>): ${KEY} <description>`, staging specific files, never `git add -A`.

## 5. Internal code review, before any PR exists

Launch a **sub-agent** to review the committed branch. Give it the ticket and the branch — nothing
else:

```
Agent(
  subagent_type = "general-purpose",
  prompt = "Review the changes on this branch against the merge base with origin/main.
            Follow the instructions in .claude/skills/code-review/SKILL.md exactly, with
            input `--local`. The change is meant to implement: <ticket summary + acceptance
            criteria>. Report the findings in the format that skill specifies."
)
```

**Do not pass your plan, your reasoning, or your summary of what you did.** The value here is that
the reviewer has no idea what you intended — it sees only the diff and the ticket, so a gap between
them shows up as a finding instead of being smoothed over. Passing your rationale in is the one
mistake that makes this whole step decorative.

Act on what comes back:

- **LOOKS GOOD** or **ADVISORY** (all findings 75-84) → continue to the PR. Carry advisory findings
  into the PR body so the human reviewer sees them.
- **NEEDS ATTENTION** (anything ≥ 85) → fix it, re-run step 4, and review again with a **fresh**
  sub-agent. Never re-use the previous reviewer: it already knows the code and will read its own
  earlier findings as resolved.
- **Two rounds of ≥ 85 findings** → stop. Report the findings and what you tried. Two failed
  rounds means the disagreement is about design, and a third round won't settle it.

## 6. Check the ticket's acceptance criteria

Walk each acceptance criterion and mark it met / partly met / not met, using the evidence from
step 4. Fix the gaps. If you're still short after two attempts, don't stop — carry them into the
PR body under "Not done", stated loudly.

## 7. Open the PR

```bash
git push -u origin $(git branch --show-current)
gh pr create --title "<type>(<scope>): ${KEY} <description>" --body-file -
```

Body:

```
## Summary
[2-3 bullets: what changed and why]  ·  Jira: ABC-123

## What changed, file by file
- `path/to/file` — [what changed] · [why] · [what we gain]
(one line per file, plain words, every changed file listed)

## Acceptance criteria
[criterion / status / evidence]

## Internal review
[Reviewed by a sub-agent before this PR was opened: status, plus any advisory findings kept open]

## Verification
lint [result] · tests [N passed] · manual [scenarios + results]

## Not done / follow-ups
[anything skipped or deferred — or "nothing"]
```

Then comment the PR link on the ticket and move it to In Review:

```bash
curl -s -u "$JIRA_EMAIL:$JIRA_TOKEN" -X POST -H 'Content-Type: application/json' \
  "$JIRA_BASE/rest/api/3/issue/${KEY}/comment" \
  -d '{"body":{"type":"doc","version":1,"content":[{"type":"paragraph","content":[{"type":"text","text":"PR: <url>"}]}]}}'
```

Finish with one line: ticket, branch, PR URL, lint and test results, and the internal review
outcome.
